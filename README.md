# Fluig em Docker (para desenvolvimento)

Ambiente de desenvolvimento local do **Fluig 2.0.0** ou **Fluig 1.8.2** (TOTVS) rodando em Docker.

> O repositório **não contém** o instalador do Fluig. Ele deve ser baixado separadamente no portal TOTVS e extraído em `image/installer/` antes do build.

Para o passo a passo completo de instalação, consulte [INSTALLATION.md](INSTALLATION.md).

---

## Pré-requisitos

- Docker Desktop instalado e em execução
- Mínimo **8 GB de RAM** disponível para o Docker
- Instalador para Linux do Fluig 2.0.0 ou 1.8.2, extraído em `image/installer/`

---

## Início rápido

Copie o arquivo `.env.example` o renomeando para `.env`. Ex: `cp .env.example .env`.

Altere as informações necessárias (versão do Fluig a ser instalada, por exemplo).

```bash
# 1. Extraia o instalador do Fluig em image/installer/

# 2. Suba os serviços (build na primeira vez — ~15 min)
docker compose up -d

# 3. Acompanhe até aparecer "Fluig is up and running right now."
docker compose logs -f fluig

# 4. Acesse http://127.0.0.1:8080/wcmadmin e crie uma empresa
#    Login: wcmadmin / Senha: adm

# 5. Acesse http://127.0.0.1:8080
```

Alterações no `.env` exigem rebuild da imagem.

---

## Serviços

| Serviço | URL | Credenciais |
|---------|-----|-------------|
| Fluig | http://127.0.0.1:8080 | wcmadmin / adm |
| WCMAdmin | http://127.0.0.1:8080/wcmadmin | wcmadmin / adm |
| MailDev | http://127.0.0.1:1080 | — |
| MySQL | localhost:3306 | root / rootpassword |

MySQL URL para DBeaver:
```
jdbc:mysql://localhost:3306/fluig?allowPublicKeyRetrieval=true&useSSL=false
```

---

## Comandos úteis

```bash
# Parar os serviços (mantém dados)
docker compose stop

# Remover containers (volumes persistem)
docker compose down

# Shell dentro do container
docker compose exec fluig bash

# Log do Fluig
docker compose logs -f fluig
```

---

## Dados persistentes

Os dados do Fluig ficam no volume Docker mapeado em `/var/fluig-volume`. Ao criar a empresa no WCMAdmin, use um subdiretório como `/var/fluig-volume/empresa001`.

Para iniciar do zero após `docker compose down`:

```bash
docker volume rm fluig-docker-dev_fluig-volume
docker volume rm fluig-docker-dev_fluig-database
```

---

## Servidor de Licenças

Sem um Servidor de Licenças configurado o Fluig executará em **modo demonstração por 7 dias**.
Configure o endereço do LS no `.env` ou no WCMAdmin, em Parâmetros da Plataforma.
