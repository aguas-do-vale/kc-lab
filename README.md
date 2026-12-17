# kc-lab

Laboratório de Keycloak.

## Pré-requisitos

- [Git](https://git-scm.com/)
- [Docker](https://docs.docker.com/get-docker/) com Docker Compose

## Clonando o projeto

```bash
git clone git@github.com:aguas-do-vale/kc-lab.git
cd kc-lab
```

## Configurando o `.env`

Crie o arquivo `.env` a partir do `.env.sample` e preencha as senhas:

```bash
cp .env.sample .env
```

Edite o `.env` e defina `POSTGRES_PASSWORD` e `KC_ADMIN_PASSWORD`:

```env
# Postgres
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=sua_senha_aqui

# keycloak
KC_ADMIN_USER=admin
KC_ADMIN_PASSWORD=sua_senha_aqui
```

## Subindo com Docker Compose

```bash
docker compose up -d
```

Verifique os logs (opcional):

```bash
docker compose logs -f keycloak
```

O Keycloak ficará disponível em [http://localhost:8080](http://localhost:8080) e a
consola de administração em [http://localhost:8080/admin](http://localhost:8080/admin),
usando as credenciais `KC_ADMIN_USER` / `KC_ADMIN_PASSWORD` definidas no `.env`.

## Parando os containers

```bash
docker compose down
```

Para remover também os dados persistidos do Postgres:

```bash
docker compose down -v
```
