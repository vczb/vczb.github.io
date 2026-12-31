---
layout: post
title: "Deployando Next.js em uma VPS: CI/CD com GitHub Actions (parte 2)"
date: 2026-12-31 18:00:00 -0300
categories: deploy
---

![Fluxo de CI/CD: código no GitHub, build e testes, imagem Docker publicada no registry e deploy verificado em uma VPS](/assets/images/20261231/ci-cd-vps.svg)

No [post anterior](https://vczb.github.io/deploy/2026/12/29/deployando-nextjs-em-uma-vps.html), mostrei como coloquei uma aplicação Next.js para rodar em uma VPS com Docker Compose, PostgreSQL, Nginx e TLS. Depois que tudo estava no ar, o próximo passo era tirar o deploy das mãos: naquela configuração, cada atualização dependia de entrar na VPS, atualizar o código, buildar a imagem e subir os containers manualmente.

Nesta parte 2 vou mostrar como montei um fluxo de CI/CD com GitHub Actions, GHCR e um usuário de deploy restrito na VPS. Também aproveitei para mover o checkout para `/opt/app`, separado do diretório home, e para limitar o acesso SSH do CI a dois comandos: `deploy` e `rollback`.

Para facilitar a leitura, os exemplos usam nomes genéricos como `seudominio.com`, `/opt/app`, `deploy`, `app_db` e `app_user`. Troque pelos nomes do seu projeto.

O resultado final é este:

- todo push ou merge na `main` roda validação e testes E2E;
- o CI constrói **uma única imagem de produção** para Linux/amd64 e roda smoke tests nessa mesma imagem;
- a imagem é publicada no GHCR com a tag do SHA completo do commit;
- o job de deploy, protegido pelo environment `production`, entra na VPS por SSH, puxa essa imagem exata, faz um dump verificado do banco, roda migrations como dono do banco, recria a aplicação e o Nginx e só registra sucesso depois que a URL pública responde saudável;
- a VPS não builda Next.js. Ela só puxa e executa a imagem que o CI já testou.

## As regras de ouro

Antes do passo a passo, vale guardar as decisões que mais evitaram dor de cabeça:

1. **Build uma vez no CI, teste essa imagem, publique essa mesma imagem.** Não construa uma imagem para testar e outra diferente para produção.
2. **Deploy por SHA completo, nunca `latest`.** `latest` pode andar para trás e deixa o rollback ambíguo.
3. **Só a `main` faz deploy.** PRs e branches apenas testam.
4. **Proteja produção com um GitHub environment e aprovação manual primeiro.** Remova a aprovação só depois de testar deploy e rollback de verdade.
5. **Rollback não roda migrations.** Imagens antigas não têm os arquivos de migration mais novos.
6. **O lock do servidor precisa cobrir checkout e deploy.** Travar apenas o script de deploy já é tarde demais.
7. **Só considere sucesso quando o site público funcionar.** Health check interno não detecta Nginx quebrado ou desatualizado.
8. **Valores públicos de build (`NEXT_PUBLIC_*`) precisam bater com os do runtime na VPS.** O CI embute esses valores no bundle do cliente.
9. **Segredos de runtime ficam só na VPS.** Nunca entram na imagem, no repositório ou em logs.

## O fluxo completo

```text
push / merge na main
      ↓
validação + testes E2E
      ↓
build de uma imagem de produção
      ↓
smoke tests nessa mesma imagem
      ↓
push ghcr.io/<usuario>/<repo>:<commit-sha>
      ↓
job de deploy (environment production, aprovação se configurada)
      ↓
SSH na VPS → pull da imagem → backup → migrations → app → Nginx
      ↓
health checks públicos passam → registra o SHA implantado
```

## Arquivos envolvidos

A implementação fica concentrada em poucos arquivos:

- `.github/workflows/ci.yml`: testes, build e smoke tests da imagem, push para o GHCR e job de deploy;
- `docker-compose.yml`: stack local, que continua buildando as imagens localmente;
- `docker-compose.deploy.yml`: override de produção, carregado apenas pelos scripts de deploy, usando a imagem do registry com tag explícita;
- `docker/deploy-wrapper.sh`: comando SSH forçado, instalado no sistema com dono `root`;
- `docker/deploy.sh`: backup, migrations, start, verificação pública e rollback.

Um exemplo do override de produção:

```yaml
# docker-compose.deploy.yml (exemplo)
services:
  app:
    image: ghcr.io/<usuario>/<repo>:${IMAGE_TAG:?informe o SHA completo}
```

Separar os arquivos é proposital. Se você colocar `image:` junto com `build:` no `docker-compose.yml` local, comandos do dia a dia podem tentar puxar uma imagem privada do GHCR, ou pior, rodar migrations a partir de uma imagem que não corresponde ao checkout. O Compose local fica orientado a build; o Compose de produção só é carregado pelo script de deploy e exige `IMAGE_TAG`.

Antes de mexer em qualquer coisa, atualize seu checkout local e confira que ele está em cima da `main` atual:

```bash
git fetch origin
git status
git log --oneline -5 origin/main
```

Se a branch de trabalho estiver atrasada em relação à `main`, traga a `main` para ela antes de finalizar as mudanças. Scripts de deploy e imagem de produção são um sistema só; teste os dois juntos.

## 1. Preparando o caminho e o usuário de deploy na VPS

### 1.1 Um caminho fixo em `/opt/app`

O wrapper de SSH que vamos instalar mais adiante usa um caminho fixo. Neste exemplo, `/opt/app`. Ter um caminho previsível e fora do home também simplifica permissões e deixa claro que aquele checkout é operacional, não uma pasta pessoal.

O checkout precisa conter:

- o arquivo `.env`;
- a pasta de uploads;
- o diretório de backups;
- e continuar usando o mesmo projeto e volume do Docker Compose.

Se o seu checkout hoje está em outro lugar, não clone um repositório novo em cima de uma instalação existente: você perderia `.env`, uploads e backups. Mova o checkout completo durante uma janela de manutenção, preservando também o projeto/volume do Compose. **Atenção:** nunca use `docker compose down -v` nesse processo, porque o `-v` remove volumes e pode apagar os dados do banco. Faça um backup antes de mover qualquer coisa.

### 1.2 Criando o usuário dedicado

Se ainda não existir, crie um usuário dedicado para o deploy. Nos exemplos usamos `deploy`:

```bash
sudo adduser --disabled-password --gecos "" deploy
sudo usermod -aG docker deploy
```

**Atenção:** pertencer ao grupo `docker` equivale a ter acesso administrativo à VPS, já que é possível montar diretórios e rodar containers como root. Use essa conta somente para deploy e não a compartilhe com outras finalidades.

Verifique em uma sessão nova do usuário que todas as ferramentas necessárias estão disponíveis:

```bash
sudo -iu deploy
docker ps
docker compose version
git --version
flock --version
curl --version
exit
```

### 1.3 Dando acesso de leitura ao GitHub para a VPS

O deploy precisa buscar a `main` no repositório. O CI tem uma chave SSH para **entrar na VPS**, mas isso não dá à VPS permissão para acessar o GitHub. São dois acessos diferentes: configure uma deploy key somente leitura (ou outra credencial de leitura) no repositório e teste com o usuário `deploy`:

```bash
cd /opt/app
sudo -u deploy git fetch --prune origin \
  "+refs/heads/main:refs/remotes/origin/main"
```

O diretório `/opt/app` e o checkout devem pertencer ao usuário `deploy`. Se precisar ajustar permissões, faça backup e altere apenas o checkout; não saia rodando `chown -R` no sistema inteiro.

### 1.4 Conferindo permissões e o `.env`

Proteja o `.env` e os diretórios de runtime:

```bash
cd /opt/app
sudo chown deploy:deploy .env
sudo chmod 600 .env

sudo -u deploy mkdir -p backups public/uploads
sudo chmod 700 backups
```

Antes de ajustar os uploads, faça backup de `public/uploads` e confirme qual UID/GID o processo da aplicação usa dentro do container. Os comandos abaixo alteram apenas essa pasta, nunca o checkout todo:

```bash
sudo chown -R "${APP_UID:-1000}:${APP_GID:-1000}" public/uploads
find public/uploads -type d -exec chmod 755 {} +
find public/uploads -type f -exec chmod 644 {} +
```

No `.env`, confira os nomes das variáveis (nunca publique os valores):

- `TOKEN_SECRET`, `DB_PASSWORD` e `NEXT_PUBLIC_BASE_URL` são obrigatórias;
- `DATABASE_URL` deve ficar vazia ou comentada para esse fluxo automatizado;
- os valores `NEXT_PUBLIC_*` precisam ser iguais aos configurados no GitHub;
- `DB_APP_USER` e `DB_APP_PASSWORD` são a role restrita de runtime, quando configurada; as migrations usam o dono do banco, `DB_USER` e `DB_PASSWORD`;
- a variável que sobrescreve a imagem, se existir, é opcional e normalmente fica vazia, usando a imagem padrão do GHCR.

O script de deploy rejeita uma `DATABASE_URL` preenchida de propósito. Como o Knex prefere `DATABASE_URL` às variáveis `DB_*`, se ela estiver definida o backup, as migrations e a aplicação podem apontar para bancos diferentes sem ninguém perceber. Para esse fluxo com o PostgreSQL do Compose, deixe-a desligada.

Para atualizar o checkout usado como base:

```bash
cd /opt/app
sudo -u deploy git checkout --detach --force origin/main
```

**Atenção:** a flag `--force` descarta alterações locais em arquivos versionados. Faça backup antes e confirme que só existem mudanças intencionais no checkout. Arquivos ignorados, como `.env`, uploads e backups, não são removidos por esse comando.

**Checkpoint:** o `git fetch` funciona como `deploy`, o `.env` está com modo `600`, uploads são graváveis pelo UID da aplicação, os backups estão protegidos e `DATABASE_URL` está vazia ou comentada.

## 2. Configurando o GitHub

### 2.1 Variáveis do repositório

Em **Settings → Secrets and variables → Actions → Variables**, configure os valores públicos usados no build:

| Variável | Valor de exemplo |
| --- | --- |
| `NEXT_PUBLIC_BASE_URL` | `https://seudominio.com` |
| `NEXT_PUBLIC_SITE_URL` | `https://seudominio.com` |
| `NEXT_PUBLIC_GTM_ID` | seu ID ou vazio |
| outras `NEXT_PUBLIC_*` opcionais | seu valor ou vazio |

Esses valores são públicos e entram no bundle do cliente durante o build da imagem. Eles ficam no nível do repositório porque o job que constrói a imagem roda antes do environment protegido de produção. Mantenha-os idênticos aos valores equivalentes no `.env` da VPS; se o cliente e o servidor discordarem, algumas funcionalidades quebram de forma sutil.

### 2.2 Criando o environment `production`

Em **Settings → Environments → New environment**, crie um environment chamado exatamente:

```text
production
```

Na configuração inicial:

- adicione você mesmo como **required reviewer**;
- restrinja os deploys à branch `main`.

Adicione uma variável de environment, por exemplo:

```text
DEPLOY_USER=deploy
```

E três segredos de environment:

| Segredo | Conteúdo |
| --- | --- |
| `DEPLOY_HOST` | hostname ou IP da VPS usado na verificação de host |
| `DEPLOY_SSH_KEY` | conteúdo completo da chave privada dedicada do CI |
| `DEPLOY_KNOWN_HOSTS` | host key da VPS, previamente verificada |

Os segredos de SSH ficam no environment, e não no repositório, para que jobs não confiáveis não consigam lê-los. As variáveis públicas de build ficam no repositório; os segredos de runtime ficam apenas no `.env` da VPS.

**Checkpoint:** o environment `production` existe, exige aprovação e restringe o deploy à `main`. Só o job de deploy acessa os segredos de SSH.

## 3. Gerando a chave SSH dedicada do CI

Não use sua chave administrativa pessoal. Gere uma chave específica para o CI, no seu computador:

```bash
ssh-keygen \
  -t ed25519 \
  -N "" \
  -f ~/.ssh/app-ci-deploy \
  -C ci-deploy
```

Isso cria:

- `~/.ssh/app-ci-deploy`: chave privada, que vai para o segredo `DEPLOY_SSH_KEY` no GitHub;
- `~/.ssh/app-ci-deploy.pub`: chave pública, que vai para uma linha restrita na VPS.

O workflow usa SSH em modo não interativo (`BatchMode=yes`), então essa chave específica não deve ter passphrase. Nunca faça commit de nenhuma das duas.

Depois, verifique a host key da VPS fora do canal SSH, para evitar configurar o CI com a chave de um interceptador. Na VPS, mostre a fingerprint:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

No seu computador, colete a chave do mesmo host que será usado em `DEPLOY_HOST` e compare as fingerprints:

```bash
ssh-keyscan -t ed25519 <VPS_HOST> > ~/.ssh/app_known_hosts
ssh-keygen -lf ~/.ssh/app_known_hosts
```

As duas fingerprints precisam bater. Só depois de conferir, cole o conteúdo de `~/.ssh/app_known_hosts` no segredo `DEPLOY_KNOWN_HOSTS`. Não desative a verificação de host key para “resolver” um erro de fingerprint.

**Checkpoint:** a chave privada está no GitHub, a pública está pronta para a VPS e a fingerprint da host key foi conferida.

## 4. Instalando o wrapper SSH restrito na VPS

Antes de instalar como root, revise o conteúdo de `docker/deploy-wrapper.sh` no checkout. Se estiver de acordo, instale uma cópia com dono `root` em `/usr/local/bin/app-deploy`:

```bash
cd /opt/app
sudo install -m 755 -o root -g root \
  docker/deploy-wrapper.sh \
  /usr/local/bin/app-deploy
```

Se o diretório `.ssh` ainda não existir, crie-o já com as permissões certas:

```bash
sudo install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
sudo touch /home/deploy/.ssh/authorized_keys
sudo chown deploy:deploy /home/deploy/.ssh/authorized_keys
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Adicione **uma linha** ao arquivo `/home/deploy/.ssh/authorized_keys`, usando a chave pública do CI:

```text
command="/usr/local/bin/app-deploy",restrict ssh-ed25519 AAAA... ci-deploy
```

Troque `AAAA...` pelo corpo da chave pública de `~/.ssh/app-ci-deploy.pub` e não apague chaves que já existam no arquivo. A opção `restrict` desabilita encaminhamentos e outros recursos SSH, e o `command=` força qualquer conexão com essa chave a executar apenas o wrapper.

Ajuste as permissões do diretório `.ssh` (altere apenas essa pasta; não aplique `chown -R` no home inteiro):

```bash
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
sudo chown -R deploy:deploy /home/deploy/.ssh
```

O wrapper aceita apenas dois comandos:

```text
deploy <40-caracteres-do-sha>
rollback <40-caracteres-do-sha>
```

Ele segura o mesmo lock de servidor usado em deploys manuais e mantém esse lock durante toda a operação. No `deploy`, isso inclui `git fetch`, conferência do SHA e checkout antes de chamar `docker/deploy.sh`: o wrapper busca a `origin/main` atual, rejeita o pedido se o SHA solicitado não for o HEAD atual da `main` e só então faz checkout exato desse commit. No `rollback`, o SHA é justamente um release anterior, então essa conferência de HEAD não se aplica e o checkout atual é mantido — é dele que vêm as configurações de Compose e Nginx usadas na volta.

Como a cópia instalada é de propriedade do `root`, futuras alterações no repositório não atualizam automaticamente `/usr/local/bin/app-deploy`. Se o wrapper mudar em um commit novo, reinstale com o mesmo comando `sudo install ...`.

**Checkpoint:** `/usr/local/bin/app-deploy` é do `root`, tem modo `755`, e o `authorized_keys` tem a linha com `command=` e `restrict`.

## 5. Autenticando a VPS no GHCR

A imagem de produção fica em um pacote privado do GHCR. Crie um token do GitHub com permissão somente de leitura de pacotes (`read:packages`) e faça login na VPS como o usuário `deploy`:

```bash
sudo -iu deploy
docker login ghcr.io -u <seu-usuario-github>
```

Cole o token quando o `docker login` pedir a senha. Não coloque o token em `~/.bash_history`, em arquivos do repositório, no `.env` ou em anotações públicas. Se o seu ambiente permitir, configure um credential helper para não deixar o token em texto puro.

Na primeira execução bem-sucedida do job que publica a imagem, o pacote aparece nas configurações do pacote no GitHub. Se o CI não conseguir publicar, verifique nas configurações do pacote se ele está conectado ao repositório correto e se o GitHub Actions tem permissão de escrita. A VPS precisa apenas de leitura.

**Checkpoint:** `docker login` funciona como `deploy` e nenhum token foi salvo no repositório.

## 6. O que acontece a cada push na `main`

O fluxo de branches fica assim:

- PRs e branches de feature rodam validação e testes E2E, mas não publicam imagem nem fazem deploy;
- merge na `main` dispara a sequência completa: validação + E2E → build da imagem de produção → smoke tests nessa mesma imagem → push da imagem com tag do SHA → job de deploy no environment `production`.

O job de deploy espera a aprovação, se o required reviewer estiver ativo, e então usa a chave SSH dedicada para chamar o wrapper na VPS com o SHA completo. O servidor recusa um deploy cujo SHA não seja mais o HEAD atual de `origin/main`; se a `main` avançou depois daquela execução, use o workflow mais recente que passou em vez de reexecutar o antigo.

Além disso, a concorrência do workflow é configurada por ref para serializar execuções, mas isso não garante ordem de conclusão. Por isso a conferência de SHA atual também acontece no servidor.

**Checkpoint:** os jobs `validation`, `e2e`, `production-image` e `deploy` aparecem verdes. Se o deploy estiver aguardando revisão, aprove.

## 7. O que o script de deploy faz na VPS

Na VPS, `docker/deploy.sh deploy <sha>` exige que o checkout esteja exatamente no `<sha>` solicitado e executa, em ordem:

1. adquire o lock do servidor, se ele ainda não tiver sido herdado do wrapper;
2. carrega o `.env`, recusa segredos obrigatórios ausentes e recusa `DATABASE_URL` preenchida;
3. confere se o SHA do checkout é o SHA pedido;
4. puxa a imagem com tag exata do SHA e verifica se as imagens locais de Nginx e PostgreSQL estão presentes;
5. sobe o PostgreSQL e espera ele ficar pronto;
6. cria um dump pré-deploy em arquivo temporário, valida com `pg_restore --list` e só então renomeia de forma atômica para o nome final;
7. roda as migrations com o usuário dono do banco (`DB_USER`/`DB_PASSWORD`), limpando `DATABASE_URL` apenas nesse container temporário;
8. roda validações específicas da aplicação, quando existirem;
9. recria a aplicação e espera o healthcheck do container, que também verifica o banco;
10. valida a configuração do Nginx **depois** que a aplicação nova já está rodando;
11. recria o Nginx à força para ele recarregar configurações montadas via bind mount e resolver de novo o upstream da aplicação;
12. faz os health checks públicos: segue no máximo cinco redirects, exige HTTP 200 e o payload esperado de banco saudável no endpoint de health, além de HTTP 200 na home;
13. só depois de tudo isso grava de forma atômica o SHA implantado e o SHA anterior.

Em caso de falha, o script sai com código diferente de zero, mostra os logs recentes da aplicação e do Nginx e, se a aplicação já tiver sido substituída, imprime o comando de rollback disponível.

Recriar a aplicação e o Nginx causa uma breve interrupção. Esse fluxo não é zero-downtime: clientes SSE desconectam e reconectam, e limites de taxa mantidos em memória do processo são zerados.

**Checkpoint:** os containers estão saudáveis, o site público responde e o SHA registrado pelo script bate com o commit implantado.

## 8. Verificando o deploy

De qualquer máquina, confira a saúde pública e a home:

```bash
curl -fsSL --max-redirs 5 https://seudominio.com/api/health
printf '\n'
curl -fsSL --max-redirs 5 -o /dev/null -w '%{http_code}\n' https://seudominio.com/
```

Esperado: o JSON de health contém o indicador de banco saudável e a home retorna `200`.

Na VPS:

```bash
cd /opt/app
cat backups/deployed-sha
docker compose ps
```

O SHA registrado deve ser o mesmo commit da `main` que acabou de ser implantado. Vale também entrar na aplicação, navegar pelas telas principais e fazer um upload autenticado de imagem para confirmar que os uploads continuam funcionando.

Para olhar logs, evite greps muito amplos como `error`, `500` ou `warn`: eles encontram datas, user agents, códigos de status em logs de acesso e mensagens normais de inicialização. Prefira filtrar logs estruturados da aplicação por nível e status:

```bash
cd /opt/app
docker compose logs --since=2h app | grep -E '"level":"(warn|error)"|"status":5[0-9]{2}'
docker compose logs --since=2h nginx
```

Confira também o log de inicialização da aplicação separadamente, porque uma mensagem de erro antiga no histórico pode não ter relação com o deploy atual.

**Checkpoint:** containers saudáveis, SHA correto, home e health respondendo, upload funcionando e nenhum erro real nos logs do período.

## 9. Ensaio de rollback (não pule esta parte)

Rollback só é confiável depois de testado. Faça o ensaio depois de pelo menos dois deploys bem-sucedidos, quando já existe um SHA anterior registrado e imagens em cache. **Atenção:** o rollback recria aplicação e Nginx e causa uma breve interrupção. Faça isso em uma janela sem clientes e com um dump verificado em mãos.

Para voltar ao release anterior:

```bash
cd /opt/app
cat backups/previous-sha
docker/deploy.sh rollback "$(cat backups/previous-sha)"
```

Também é possível disparar o rollback pela chave restrita do CI, a partir do seu computador:

```bash
ssh -i ~/.ssh/app-ci-deploy \
  -o UserKnownHostsFile=~/.ssh/app_known_hosts \
  -o StrictHostKeyChecking=yes \
  deploy@<VPS_HOST> "rollback <SHA_ANTERIOR>"
```

O modo de rollback é deliberadamente diferente do deploy:

- usa as imagens da aplicação, Nginx e PostgreSQL já presentes no cache local;
- **não** puxa nada do registry;
- **não** roda migrations;
- usa a configuração de Compose e Nginx do checkout atual;
- recria aplicação e Nginx e repete os health checks públicos;
- só registra o novo estado se os checks passarem.

Isso torna o rollback seguro apenas quando a aplicação mais antiga ainda é compatível com o schema atual do banco. Migrations devem seguir o padrão expand/contract quando você precisa dessa compatibilidade. Se o schema novo for incompatível com a aplicação antiga, não faça rollback às cegas: restaure o dump verificado em um procedimento com downtime controlado.

Depois do ensaio, volte para o commit atual:

```bash
cd /opt/app
docker/deploy.sh deploy "$(git rev-parse HEAD)"
```

**Checkpoint:** o rollback sobe saudável e passa nos checks públicos, e o redeploy do commit atual também.

## 10. Removendo a aprovação manual

Só depois que deploy e ensaio de rollback passarem:

1. volte em **Settings → Environments → production**;
2. remova o required reviewer se quiser que toda alteração na `main` seja implantada automaticamente;
3. mantenha a restrição de branch para `main` e todos os segredos de SSH no environment.

Lembre que cada deploy ainda recria aplicação e Nginx por alguns instantes.

## Problemas que apareceram e como foram resolvidos

### Branch atrasada e imagem de produção mudaram juntas

A primeira branch de deploy estava baseada em um commit antigo. Enquanto isso, a `main` já tinha mudado para uma imagem standalone do Next.js, com usuário não-root e outro comando de migration. O script antigo rodava um comando que nem existia mais na imagem nova.

A correção foi sempre buscar a `main` atual antes de finalizar mudanças e rodar de novo os testes de build e smoke da imagem. Scripts de deploy e imagem de produção precisam ser testados como um conjunto.

### Um workflow antigo poderia sobrescrever um deploy mais novo

Concorrência no nível do job apenas serializa execuções; dois pushes podiam terminar validação e build fora de ordem, e o mais antigo acabar implantando depois do mais novo.

Além de serializar o workflow por ref, o servidor passou a comparar o SHA pedido com o HEAD atual de `origin/main` recém-buscado. Execuções antigas falham com uma mensagem de deploy obsoleto, e a solução é usar o workflow mais recente da `main`.

### O lock era adquirido tarde demais

O wrapper fazia checkout antes de o script de deploy pegar o `flock`. Um segundo deploy podia trocar o checkout no meio do primeiro, misturando versões de Compose, Nginx e scripts.

A correção foi pegar o lock no wrapper antes de qualquer alteração de estado e passá-lo para o script de deploy. Execuções manuais usam o mesmo lock. O checkout não pode ser alterado antes de obter o lock.

### Nginx não atualizava depois de mudar a aplicação

A aplicação ficava saudável, mas o Nginx podia continuar com um upstream antigo em cache ou com uma configuração montada via bind mount que não tinha sido recarregada. E rodar `nginx -t` cedo demais falhava porque o upstream ainda não resolvia antes de o container da aplicação existir.

Por isso o deploy espera a aplicação nova ficar saudável, valida o Nginx depois disso, recria o container do Nginx em todo deploy e só então verifica a URL pública. Healthcheck interno não substitui teste passando pelo Nginx.

### Redirect podia passar como saúde pública

`curl -f` aceita códigos `3xx`, então uma URL que redirecionava podia parecer saudável sem chegar ao destino esperado.

A verificação passou a seguir no máximo cinco redirects e exigir HTTP 200 no final, além do payload de banco saudável no endpoint de health. O SHA implantado só é atualizado depois disso.

### Rollback quebrado por migrations e registry

Num teste de rollback, a imagem antiga tentou rodar migrations que não existiam nela mesma, e o Knex rejeitou o diretório como corrompido. Além disso, o rollback tentava puxar imagens do registry, então uma indisponibilidade do registry impedia usar a imagem anterior que já estava em cache.

A solução foi separar o modo de rollback: sem pull, sem migrations, usando apenas imagens em cache e repetindo os health checks públicos. Migrations devem ser compatíveis para trás quando o rollback é necessário.

### `DATABASE_URL` podia apontar para outro banco

Como o Knex dá prioridade a `DATABASE_URL`, uma variável esquecida podia fazer o backup apontar para o banco do Compose enquanto as migrations iam para outro banco, ou ignorar os usuários configurados em `DB_*`.

O deploy automatizado passou a recusar `DATABASE_URL` preenchida e a limpá-la explicitamente no container temporário que roda migrations como dono do banco. Para banco externo, o certo é um procedimento separado e explícito.

### Dump com falha deixava arquivo parcial parecendo válido

Redirecionar `pg_dump` diretamente para o nome final do backup deixa um arquivo incompleto se o comando falhar no meio.

A correção foi gerar o dump em arquivo temporário, validar com `pg_restore --list` e só renomear de forma atômica se a validação passar. Se falhar, o temporário é removido. Ou o backup é verificado, ou não existe backup.

### Segredos e valores no lugar errado

O que funcionou foi separar claramente cada tipo de valor:

- variáveis do repositório para `NEXT_PUBLIC_*`, que são públicos e entram no build;
- segredos do environment `production` para host, chave SSH e host key da VPS;
- `.env` da VPS para segredos de runtime, como tokens, senhas do banco e integrações;
- `DB_USER`/`DB_PASSWORD` encaminhados por nome (`-e DB_USER -e DB_PASSWORD`), sem colocar senha em argumentos de processo;
- host key fixada com `StrictHostKeyChecking=yes` e `authorized_keys` usando `restrict` mais comando forçado.

### Três acessos que precisam existir separadamente

Vale lembrar que são três permissões diferentes:

1. **CI → VPS:** chave SSH dedicada, limitada ao wrapper com `deploy`/`rollback`;
2. **VPS → GitHub:** acesso somente leitura ao repositório para `git fetch`;
3. **Docker da VPS → GHCR:** login com token de leitura de pacotes.

Além disso, o wrapper instalado em `/usr/local/bin/app-deploy` é de propriedade do `root` e não é atualizado pelo checkout; e o usuário `deploy` precisa de acesso ao Docker, o que equivale a acesso administrativo à VPS.

### Primeiro deploy sem imagem anterior no GHCR

O primeiro deploy via CI não tem um release anterior no GHCR para onde voltar. Antes de aprovar o primeiro deploy, mantenha a imagem atual boa em cache/local e faça um backup manual. Só remova a aprovação manual depois que existir pelo menos um segundo deploy e o ensaio de rollback tiver funcionado.

### Logs barulhentos

Greps amplos por `500`, `error` ou `warn` encontram datas, user agents e mensagens normais de inicialização, dando falsa impressão de problema. Filtrar campos estruturados de nível e status, e olhar cada serviço separadamente, reduz muito o ruído.

## Troubleshooting rápido

| Sintoma | O que conferir |
| --- | --- |
| `Refusing stale deployment` | A `main` avançou. Use o workflow mais recente que passou em vez de reexecutar o antigo. |
| Falha de verificação da host key | `DEPLOY_HOST` precisa ser o mesmo host usado no `ssh-keyscan`, e `DEPLOY_KNOWN_HOSTS` precisa ter a chave conferida. |
| Erro de formato/permissão na chave SSH | Cole a chave privada completa em `DEPLOY_SSH_KEY` e confira a linha forçada em `authorized_keys`. |
| `denied` ou `unauthorized` no GHCR | Permissões do pacote no GitHub e login da VPS com token de leitura de pacotes. |
| Rejeição de `DATABASE_URL` | Deixe a variável vazia ou comentada no `.env`; não tente contornar a checagem. |
| Imagem ausente no rollback offline | O modo offline exige imagens em cache de aplicação, Nginx e PostgreSQL. Restaure ou faça uma tag da imagem antes de tentar de novo. |
| Health check público falha | Veja logs da aplicação e do Nginx, DNS/TLS e se o Nginx alcança a aplicação nova. O estado de deploy não avança. |
| Mudança no wrapper não fez efeito | Reinstale `docker/deploy-wrapper.sh` como `/usr/local/bin/app-deploy` com dono `root`. |

## Rollback de emergência

Existem duas situações diferentes. Decida qual é a sua antes de rodar comandos.

### Caso 1: deploy ruim, mas a VPS está acessível

Entre na VPS com o seu acesso administrativo (a chave do CI não serve aqui, ela só executa o wrapper), mude para o usuário de deploy, veja o estado atual e faça o rollback para a imagem anterior em cache:

```bash
ssh <seu-usuario-admin>@<VPS_HOST>
sudo -iu deploy
cd /opt/app
cat backups/deployed-sha
cat backups/previous-sha 2>/dev/null || true
docker compose ps
docker/deploy.sh rollback "$(cat backups/previous-sha)"
```

Se você souber um SHA bom a partir dos logs do deploy que falhou, passe ele diretamente. Se ainda não existir um SHA anterior registrado, use um SHA/imagem boa conhecida que esteja em cache local.

Depois verifique imediatamente:

```bash
curl -fsSL --max-redirs 5 https://seudominio.com/api/health
printf '\n'
curl -fsSL --max-redirs 5 -o /dev/null -w '%{http_code}\n' https://seudominio.com/
docker compose logs --tail=100 app nginx
```

Se o que quebrou foi a configuração de Compose ou Nginx do próprio checkout, o rollback do script restaura a imagem mas continua usando os arquivos atuais. Nesse caso, com backup e em janela de manutenção, volte o checkout para um commit bom antes de rodar o rollback:

```bash
cd /opt/app
git fetch origin
git checkout --detach --force <SHA_BOM>
docker/deploy.sh rollback <SHA_BOM>
```

**Atenção:** `git checkout --force` descarta alterações locais em arquivos versionados. Faça backup antes.

Se o schema novo for incompatível com a aplicação antiga, não faça rollback nem rode migration downs automaticamente. Mantenha o serviço parado ou degradado e restaure o dump verificado de antes do deploy em um procedimento controlado com downtime.

### Caso 2: a VPS está quebrada ou inacessível

Nesse cenário o script na VPS não pode ajudar. Para conseguir reconstruir em outro servidor, você precisa ter fora da VPS:

- acesso ao GitHub e a tag da imagem boa no GHCR;
- uma cópia do `.env`;
- uma cópia de `public/uploads`;
- um dump verificado do PostgreSQL copiado para fora da VPS;
- acesso ao DNS e meios de acessar a nova VPS.

O roteiro de recuperação em uma VPS nova é: provisionar Docker, Compose, Git, curl e `flock`; criar o usuário `deploy`; preparar `/opt/app` com o repositório e restaurar `.env`, uploads e backups; subir o PostgreSQL e restaurar o dump verificado; autenticar o Docker no GHCR como `deploy`; fazer checkout do commit bom; instalar o wrapper com dono `root` e configurar a chave SSH autorizada; implantar a imagem escolhida e conferir health e home; por fim, atualizar o DNS se o IP mudou. Não apague a VPS antiga nem o disco dela antes de validar a nova.

## Cuidados contínuos

Alguns cuidados valem como rotina depois que o fluxo está funcionando:

- agendar dumps periódicos do PostgreSQL e definir retenção;
- copiar dumps e `public/uploads` de forma criptografada para fora da VPS;
- fazer testes de restauração periodicamente, não só backup;
- manter um monitor externo para o endpoint de health e alertas de erros 5xx ou falhas de envio de e-mail;
- limpar dumps e imagens antigas mantendo pelo menos uma geração para rollback;
- evitar `docker system prune` como limpeza de rotina, porque ele pode remover imagens e recursos necessários para um rollback offline.

## Fluxo do dia a dia

Depois de tudo configurado, o desenvolvimento continua normal:

```bash
# 1. Trabalhe em uma branch
git switch -c minha-alteracao

# 2. Rode os testes locais usando um banco descartável
npm run typecheck
npm run lint
npm test

# 3. Commit e push da branch
git add <arquivos>
git commit -m "Descreva a mudança"
git push -u origin minha-alteracao

# 4. Abra o PR e aguarde os checks passarem
# 5. Faça merge na main
# O GitHub Actions valida, constrói e testa a imagem, publica por SHA
# e faz o deploy (ou aguarda aprovação, se configurada).
```

Depois do deploy, confira o health e a home mais uma vez. Com isso, o deploy deixa de ser uma sequência manual de comandos e passa a ser consequência de um merge na `main`, com verificação pública, backups antes de migrations e rollback testado fazendo parte do processo.

Vlw
