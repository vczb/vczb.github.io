---
layout: post
title: "Deployando NextJS em uma VPS"
date: 2026-12-29 19:00:00 +0530
categories: deploy
---

Eu já queria ter feito este post alguns anos atrás quando lancei (ou melhor, tentei lançar) pela primeira vez o projeto aro20 (www.aro20.com). Da primeira vez foi bem mais complicado do que agora, porque naquela época ainda não tinha IA, tive diversos pepinos e não documentei direito. Comecei a escrever a publicação, mas nunca terminei.

Bom, agora relancei o projeto e com a ajuda da IA consegui fazer tudo de primeira de forma muito eficiente. Então quero compartilhar com vocês como foi esse processo e quais etapas foram executadas.

O ambiente final ficou assim:

- Ubuntu 24.04 na VPS
- Docker Compose rodando Next.js, PostgreSQL 17 e Nginx
- `aro20.com` como aplicação principal, `www.aro20.com` redirecionando para o domínio principal e `admin.aro20.com` para a administração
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
```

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
sudo docker compose version
```

## 3. Gerando o `.env` de produção

Esse bloco gera `TOKEN_SECRET`, `DB_PASSWORD` e `DB_APP_PASSWORD` com valores aleatórios, cria a configuração do usuário separado da aplicação, pede a API key do Resend sem exibir na tela, define o remetente padrão e deixa as integrações opcionais de GTM e WhatsApp desabilitadas até serem configuradas.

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

  read -rp "Verified sender [Aro20 <support@aro20.com>]: " EMAIL_FROM_INPUT
  EMAIL_FROM="${EMAIL_FROM_INPUT:-Aro20 <support@aro20.com>}"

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

META_APP_ID=
META_APP_SECRET=
NEXT_PUBLIC_WHATSAPP_APP_ID=
NEXT_PUBLIC_WHATSAPP_CONFIG_ID=
WHATSAPP_GRAPH_VERSION=v23.0
WHATSAPP_TEMPLATE_NAME=
WHATSAPP_TEMPLATE_LANGUAGE=pt_BR

DB_HOST=localhost
DB_PORT=5432
DB_NAME=aro20_db
DB_USER=aro20_user
DB_PASSWORD=$DB_PASSWORD

DB_APP_USER=aro20_app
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
apt-get update
apt-get install -y certbot

read -rp "Email for Let's Encrypt expiration notices: " CERTBOT_EMAIL

certbot certonly \
  --standalone \
  --preferred-challenges http \
  --non-interactive \
  --agree-tos \
  --no-eff-email \
  --email "$CERTBOT_EMAIL" \
  --cert-name aro20.com \
  -d aro20.com \
  -d www.aro20.com \
  -d admin.aro20.com

unset CERTBOT_EMAIL

test -f /etc/letsencrypt/live/aro20.com/fullchain.pem
test -f /etc/letsencrypt/live/aro20.com/privkey.pem
```

Como a configuração do Nginx no repositório redireciona todo o tráfego HTTP e ainda não tem uma location de ACME webroot, a renovação standalone precisa parar o Nginx por alguns instantes. Instale estes hooks de renovação:

```bash
install -d -m 755 \
  /etc/letsencrypt/renewal-hooks/pre \
  /etc/letsencrypt/renewal-hooks/post

tee /etc/letsencrypt/renewal-hooks/pre/aro20-stop-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
/usr/bin/docker stop production_nginx >/dev/null 2>&1 || true
EOF

tee /etc/letsencrypt/renewal-hooks/post/aro20-start-nginx.sh > /dev/null <<'EOF'
#!/bin/sh
/usr/bin/docker start production_nginx >/dev/null
EOF

chmod 755 \
  /etc/letsencrypt/renewal-hooks/pre/aro20-stop-nginx.sh \
  /etc/letsencrypt/renewal-hooks/post/aro20-start-nginx.sh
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
  -e DB_USER="$DB_USER" \
  -e DB_PASSWORD="$DB_PASSWORD" \
  aro20 npx knex migrate:latest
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

O login de admin fica em `https://admin.aro20.com/entrar` e exige a senha da conta mais o código de seis dígitos enviado pelo Resend.

## 9. Smoke tests antes de abrir para o público

Antes de aceitar clientes de verdade, testei todo o fluxo principal:

1. Criar uma loja e publicá-la
2. Entrar, sair e entrar de novo
3. Pedir reset de senha e concluir usando um e-mail de verdade
4. Confirmar que o código de seis dígitos do admin chega por e-mail
5. Subir uma imagem JPEG/PNG válida e confirmar que ela aparece
6. Confirmar que uma imagem com mais de 1 MB e uma imagem corrompida são rejeitadas
7. Criar um produto com estoque e fazer um pedido de teste
8. Confirmar que o estoque diminui e volta quando o pedido é cancelado
9. Abrir o link de acompanhamento do pedido do cliente
10. Testar as atualizações de pedidos em tempo real no painel da loja

Só não rode `npm test` nem `npm run test:e2e` contra o banco de produção: essas suítes criam e apagam registros reais.

## 10. O problema que apareceu depois: upload de imagens

Depois de um deploy, os uploads (especialmente fotos de celular com mais de 2 MB) pararam de funcionar em produção, mas continuavam funcionando no ambiente local.

A causa: o `docker/nginx.conf` é montado como bind mount dentro do container do Nginx, e o `docker compose up -d` não recria nem recarrega o container quando só o arquivo montado muda. A aplicação foi atualizada para aceitar imagens de até 20 MB, mas o Nginx continuou rodando a configuração antiga com `client_max_body_size 2m` e retornando `413 Request Entity Too Large` antes da requisição chegar no Next.js.

Para diagnosticar sem estar autenticado:

```bash
# Requisição pequena: deve retornar 401 JSON da aplicação.
curl -sS -o /dev/null -w '%{http_code}\n' -X POST \
  -H 'Content-Type: multipart/form-data; boundary=probe' \
  --data-binary $'--probe--\r\n' \
  https://aro20.com/api/upload

# Requisição de 3 MB: também deve retornar 401 depois da correção.
# Uma resposta 413 em HTML significa que o Nginx ainda está com o limite antigo de 2 MB.
curl -sS -o /dev/null -w '%{http_code}\n' -X POST \
  -H 'Content-Type: multipart/form-data; boundary=probe' \
  --data-binary @<(head -c 3000000 /dev/zero) \
  https://aro20.com/api/upload
```

A correção:

```bash
cd ~/aro20
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
# Ou recriando o container:
docker compose up -d --force-recreate nginx
```

Depois disso, a requisição de 3 MB sem autenticação passa a retornar `401` da aplicação em vez de `413` do Nginx.

A prevenção é lembrar que qualquer mudança no `docker/nginx.conf` (limite de upload, headers de segurança, locations, regras de log) exige recarregar ou recriar o Nginx depois do deploy. O script de deploy da imagem no CI (`docker/deploy.sh` no branch `ci-image-deploy`) precisa incluir esse passo, porque `docker compose up -d --remove-orphans` sozinho não pega mudanças em arquivos montados via bind mount.

## Limitações importantes

O repositório ainda não tem backups automáticos fora da VPS, monitoramento de uptime nem envio de logs para outro lugar. Antes de guardar dados reais de clientes, vale a pena:

- Agendar `pg_dump` periódicos e definir uma política de retenção
- Fazer backup da pasta `public/uploads/` junto com o PostgreSQL
- Criptografar os backups e copiá-los para fora da VPS
- Adicionar um monitor externo para `https://aro20.com/api/health`
- Alertar em caso de muitos erros 5xx e falhas no envio de e-mails

E lembre-se: ao mudar qualquer variável `NEXT_PUBLIC_*`, é preciso rodar `docker compose build aro20` antes de recriar os containers. Rotacionar o `TOKEN_SECRET` invalida todas as sessões e exige reconectar a integração do WhatsApp nas lojas que a utilizam.

É isso aí, espero que tenham gostado! Se tiver alguma dúvida ou sugestão, é só abrir uma issue no [repositório do blog](https://github.com/vczb/vczb.github.io/issues).
