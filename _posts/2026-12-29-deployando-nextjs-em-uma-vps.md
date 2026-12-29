---
layout: post
title: "Deployando Next.js em uma VPS"
date: 2026-12-29 14:10:00 -0300
categories: deploy
---

![Ilustração de containers rodando em uma nuvem, com banco de dados, cadeado de TLS e uma janela do navegador](/assets/images/20261229/deploy-nextjs-vps.svg)

Eu já queria ter feito este post alguns anos atrás quando lancei (ou melhor, tentei lançar) pela primeira vez o projeto aro20 (www.aro20.com). Da primeira vez foi bem mais complicado do que agora, porque naquela época ainda não tinha IA, tive diversos pepinos e não documentei direito. Comecei a escrever a publicação, mas nunca terminei.

Bom, agora relancei o projeto e com a ajuda da IA consegui fazer de forma muito eficiente. Então quero compartilhar com vocês como foi esse processo e quais etapas foram executadas.

O ambiente final ficou assim:

- Ubuntu 24.04 na VPS
- Docker Compose rodando Next.js, PostgreSQL 17 e Nginx
- `aro20.com` como aplicação principal e `www.aro20.com` redirecionando para o domínio principal, além de um subdomínio separado para a administração
- Certificado TLS com Let's Encrypt
- Envio de e-mails transacionais com Resend
- Um usuário separado no PostgreSQL com permissões restritas para a aplicação

Nenhuma alteração no código-fonte foi necessária por causa dos domínios. As instruções abaixo assumem que o repositório está clonado em `~/aro20`; se estiver em outro caminho, é só ajustar os `cd`.

## 1. Preparando o DNS e o firewall

Antes de mais nada, crie os registros DNS apontando para o IP da sua VPS:

| Tipo | Nome | Valor |
| --- | --- | --- |
| `A` | `@` | IP da sua VPS |
| `A` | `www` | IP da sua VPS |
| `A` | `admin` | IP da sua VPS |

Só adicione registros `AAAA` se o IPv6 estiver corretamente configurado na VPS. Registros `AAAA` inválidos podem fazer o Let's Encrypt falhar.

No firewall do provedor da VPS, libere as portas TCP **22, 80 e 443**. Não exponha a porta **5432**.

## 2. Instalando Docker, Certbot e configurando o UFW

Acesse a VPS via SSH com um usuário com permissão de `sudo` e rode:

```bash
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y ca-certificates curl gnupg openssl certbot ufw

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Saia e entre de novo via SSH para o grupo `docker` valer na sessão — é isso que permite rodar os comandos `docker compose` dos próximos passos sem `sudo`. Só atenção: quem está no grupo `docker` tem, na prática, poder de root na máquina, então não coloque qualquer usuário nele.

Agora configure o UFW. Se o SSH estiver em uma porta customizada, libere essa porta antes de ativar o firewall:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw --force enable
sudo ufw status
```

Confira se o Docker Compose está disponível:

```bash
docker compose version
```

## 3. Gerando o `.env` de produção

Esse bloco gera `TOKEN_SECRET`, `DB_PASSWORD` e `DB_APP_PASSWORD` com valores aleatórios, cria a configuração do usuário separado da aplicação, pede a API key do Resend sem exibir na tela, define o remetente padrão (troque pelo seu domínio verificado) e deixa a integração opcional de GTM desabilitada até ser configurada.

Rodando tudo de uma vez:

```bash
cd ~/aro20

if [ -e .env ]; then
  echo ".env already exists; refusing to overwrite it."
else
  RESEND_API_KEY=""
  while [ -z "$RESEND_API_KEY" ]; do
    read -rsp "Resend API key: " RESEND_API_KEY
    printf '\n'
  done

  read -rp "Verified sender [Aro20 <suporte@seudominio.com>]: " EMAIL_FROM_INPUT
  EMAIL_FROM="${EMAIL_FROM_INPUT:-Aro20 <suporte@seudominio.com>}"

  TOKEN_SECRET="$(openssl rand -base64 48)"
  DB_PASSWORD="$(openssl rand -base64 32)"
  DB_APP_PASSWORD="$(openssl rand -base64 32)"

  umask 077

  cat > .env <<EOF
NEXT_PUBLIC_BASE_URL=https://aro20.com
NEXT_PUBLIC_SITE_URL=https://aro20.com
NEXT_PUBLIC_GTM_ID=
ADMIN_HOST=

TOKEN_SECRET=$TOKEN_SECRET

RESEND_API_KEY='$RESEND_API_KEY'
EMAIL_FROM='$EMAIL_FROM'

# Integrações opcionais ficam fora deste exemplo.

DB_HOST=localhost
DB_PORT=5432
DB_NAME=app_db
DB_USER=app_user
DB_PASSWORD=$DB_PASSWORD

DB_APP_USER=app_runtime
DB_APP_PASSWORD=$DB_APP_PASSWORD
EOF

  chmod 600 .env
  unset RESEND_API_KEY EMAIL_FROM_INPUT EMAIL_FROM TOKEN_SECRET DB_PASSWORD DB_APP_PASSWORD
  umask 022
fi

set -a
. ./.env
set +a

printf 'Database: %s\nOwner role: %s\nApplication role: %s\n' \
  "$DB_NAME" "$DB_USER" "$DB_APP_USER"
```

Esses valores não devem ser hashes bcrypt: o PostgreSQL e a aplicação cuidam do hash das senhas por conta própria. E nunca imprima o conteúdo do `.env` nem suba ele para logs ou commits.

## 4. Obtendo o certificado TLS

O Nginx não pode estar rodando durante a primeira requisição standalone do certificado, o que é tranquilo em uma VPS limpa:

```bash
read -rp "Email for Let's Encrypt expiration notices: " CERTBOT_EMAIL

sudo certbot certonly \
  --standalone \
  --preferred-challenges http \
  --non-interactive \
  --agree-tos \
  --no-eff-email \
  --email "$CERTBOT_EMAIL" \
  --cert-name aro20.com \
  -d aro20.com \
  -d www.aro20.com \
  -d admin.seudominio.com

unset CERTBOT_EMAIL

sudo test -f /etc/letsencrypt/live/aro20.com/fullchain.pem
sudo test -f /etc/letsencrypt/live/aro20.com/privkey.pem
```

Como a configuração do Nginx no repositório redireciona todo o tráfego HTTP e ainda não tem uma location de ACME webroot, a renovação standalone precisa parar o Nginx por alguns instantes. Instale estes hooks de renovação:

```bash
sudo install -d -m 755 \
  /etc/letsencrypt/renewal-hooks/pre \
  /etc/letsencrypt/renewal-hooks/post

sudo tee /etc/letsencrypt/renewal-hooks/pre/stop-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
/usr/bin/docker stop production_nginx >/dev/null 2>&1 || true
EOF

sudo tee /etc/letsencrypt/renewal-hooks/post/start-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
/usr/bin/docker start production_nginx >/dev/null
EOF

sudo chmod 755 \
  /etc/letsencrypt/renewal-hooks/pre/stop-nginx.sh \
  /etc/letsencrypt/renewal-hooks/post/start-nginx.sh
```

Isso causa uma pequena interrupção a cada aproximadamente 60 dias, quando o certificado é realmente renovado.

## 5. Subindo o PostgreSQL e fazendo o backup inicial

```bash
cd ~/aro20

set -a
. ./.env
set +a

install -d -m 755 public/uploads
find public/uploads -type d -exec chmod 755 {} +
find public/uploads -type f -exec chmod 644 {} +

install -d -m 700 backups

docker compose config --quiet
docker compose up -d --wait db

BACKUP_FILE="backups/pre-launch-$(date -u +%Y%m%dT%H%M%SZ).dump"

docker compose exec -T db \
  sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --format=custom' \
  > "$BACKUP_FILE"

docker compose exec -T db sh -c 'pg_restore --list' \
  < "$BACKUP_FILE" | sed -n '1,15p'
```

Confira se o backup foi criado e tem tamanho maior que zero:

```bash
ls -lh "$BACKUP_FILE"
```

## 6. Build, migrations e start da aplicação

Gere a imagem de produção do Next.js. Esse passo também gera o sitemap:

```bash
docker compose build aro20
```

As migrations devem ser aplicadas usando o **dono do banco**, não o usuário restrito da aplicação:

```bash
printf 'Migration target inside Compose: db/%s as %s\n' "$DB_NAME" "$DB_USER"

docker compose run --rm \
  -e DATABASE_URL= \
  -e DB_USER="$DB_USER" \
  -e DB_PASSWORD="$DB_PASSWORD" \
  aro20 npm run migrate
```

Agora crie o usuário restrito de runtime e dê acesso às tabelas já migradas:

```bash
docker compose exec -T db \
  psql -v ON_ERROR_STOP=1 -U "$DB_USER" -d "$DB_NAME" <<SQL
CREATE ROLE $DB_APP_USER LOGIN PASSWORD '$DB_APP_PASSWORD';

GRANT CONNECT ON DATABASE $DB_NAME TO $DB_APP_USER;
GRANT USAGE ON SCHEMA public TO $DB_APP_USER;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public TO $DB_APP_USER;

GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public TO $DB_APP_USER;

ALTER DEFAULT PRIVILEGES FOR ROLE $DB_USER IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO $DB_APP_USER;

ALTER DEFAULT PRIVILEGES FOR ROLE $DB_USER IN SCHEMA public
GRANT USAGE, SELECT ON SEQUENCES TO $DB_APP_USER;
SQL
```

Valide o catálogo de planos e suba a stack completa:

```bash
docker compose run --rm aro20 npm run plans -- validate
docker compose up -d --wait
docker compose ps
```

O container da aplicação deve ficar saudável. O PostgreSQL fica exposto apenas em `127.0.0.1:5432`, a porta do Next.js é interna e só o Nginx publica as portas 80/443.

## 7. Verificando o deploy

Saúde da aplicação e do banco:

```bash
curl -fsS https://aro20.com/api/health
printf '\n'
```

Resposta esperada:

```json
{"status":200,"message":"ok","data":{"database":"ok"}}
```

Redirecionamento de HTTP para HTTPS e headers de segurança:

```bash
curl -sS http://aro20.com/ \
  -o /dev/null \
  -w '%{http_code} %{redirect_url}\n'

curl -sSI https://aro20.com/ |
  grep -iE 'strict-transport|x-content-type|x-frame|referrer-policy|content-security|permissions-policy'
```

A requisição HTTP deve retornar um redirecionamento para `https://aro20.com/`.

Suporte a imagens com o Sharp:

```bash
docker compose exec -T aro20 \
  node -e "console.log(require('sharp').versions)"
```

Teste da renovação do certificado (isso para e sobe o Nginx rapidamente):

```bash
sudo certbot renew --dry-run
systemctl list-timers --all | grep -i certbot
curl -fsS https://aro20.com/api/health
printf '\n'
```

Se algo falhar, inspecione os logs:

```bash
docker compose logs --tail=100 aro20
docker compose logs --tail=100 nginx
docker compose logs --tail=100 db
```

Evite postar logs de produção publicamente sem remover dados de clientes, tokens e endereços IP.

## 8. Criando a primeira conta e dando acesso de admin

Acesse `https://aro20.com/cadastro` e crie sua conta de dono normalmente. As senhas são automaticamente hasheadas pela aplicação; não insira um hash de senha manualmente.

Depois, marque essa conta como admin:

```bash
cd ~/aro20

set -a
. ./.env
set +a

read -rp "Email used to register the owner account: " ADMIN_EMAIL

docker compose exec -T db \
  psql -v ON_ERROR_STOP=1 \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  -v admin_email="$ADMIN_EMAIL" \
  -c "UPDATE accounts SET is_admin = true, updated_at = NOW() WHERE lower(email) = lower(:'admin_email');"

unset ADMIN_EMAIL
```

O resultado deve ser `UPDATE 1`. Se aparecer `UPDATE 0`, o e-mail não bate com nenhuma conta cadastrada.

Depois disso, acesse a área de administração pelo subdomínio configurado e confira se o acesso está liberado.

## 9. Smoke tests antes de abrir para o público

Antes de aceitar clientes de verdade, testei todo o fluxo principal:

1. Criar uma loja e publicá-la
2. Entrar, sair e entrar de novo
3. Pedir reset de senha e concluir usando um e-mail de verdade
4. Confirmar que o acesso de administração funciona
5. Subir uma imagem JPEG/PNG válida e confirmar que ela aparece
6. Confirmar que uma imagem com mais de 20 MB e uma imagem corrompida são rejeitadas
7. Criar um produto com estoque e fazer um pedido de teste
8. Confirmar que o estoque diminui e volta quando o pedido é cancelado
9. Abrir o link de acompanhamento do pedido do cliente
10. Testar as atualizações de pedidos em tempo real no painel da loja

Só não rode `npm test` nem `npm run test:e2e` apontando para o banco de produção: testes devem rodar em um banco separado.

## 10. O problema que apareceu depois: upload de imagens

Depois de um deploy, os uploads (especialmente fotos de celular com mais de 2 MB) pararam de funcionar em produção, mas continuavam funcionando no ambiente local.

A causa: o `docker/nginx.conf` é montado como bind mount dentro do container do Nginx, e o `docker compose up -d` não recria nem recarrega o container quando só o arquivo montado muda. A aplicação foi atualizada para aceitar imagens de até 20 MB, mas o Nginx continuou rodando a configuração antiga com `client_max_body_size 2m` e retornando `413 Request Entity Too Large` antes da requisição chegar no Next.js.

O sintoma era claro: requisições pequenas chegavam na aplicação normalmente, mas as grandes morriam no Nginx com `413`, antes de chegar no Next.js.

A correção:

```bash
cd ~/aro20
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
# Ou recriando o container:
docker compose up -d --force-recreate nginx
```

A prevenção é lembrar que qualquer mudança no `docker/nginx.conf` (limite de upload, headers de segurança, locations, regras de log) exige recarregar ou recriar o Nginx depois do deploy, porque `docker compose up -d` sozinho não pega mudanças em arquivos montados via bind mount. Hoje o script de deploy já cuida disso: valida a configuração com `nginx -t` e recria o container do Nginx a cada deploy.

## Cuidados contínuos

Deploy feito não é o fim do trabalho. Para manter a aplicação saudável em produção, vale a pena:

- Agendar `pg_dump` periódicos e definir uma política de retenção
- Fazer backup da pasta `public/uploads/` junto com o PostgreSQL
- Criptografar os backups e copiá-los para fora da VPS
- Adicionar um monitor externo para o endpoint de saúde da aplicação
- Alertar em caso de muitos erros 5xx e falhas no envio de e-mails

E lembre-se: ao mudar qualquer variável `NEXT_PUBLIC_*`, é preciso rodar `docker compose build aro20` antes de recriar os containers. Rotacionar o `TOKEN_SECRET` invalida todas as sessões.

É isso aí, espero que tenham gostado! Se tiver alguma dúvida ou sugestão, é só abrir uma issue no [repositório do blog](https://github.com/vczb/vczb.github.io/issues).

Vlw
