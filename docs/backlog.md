# Backlog inicial (MVP)

## Epicos

1. Fundacao do repo e CI
2. Autenticacao e usuarios (JWT)
3. Perfil profissional
4. Pagina publica por slug
5. Personalizacao de tema/secoes

## Issues sugeridas

### 1) Bootstrap do monorepo

**Descricao**
Estruturar pastas, docs basicas e scaffolding inicial do API e Web.

**Criterios de aceitacao**
- README e CONTRIBUTING publicados
- `apps/api` criado e builda localmente
- `apps/web` com instrucoes para scaffold
- `.editorconfig` e `.gitignore` presentes

### 2) CI basico (API + Web)

**Descricao**
Pipeline GitHub Actions para build/test do API e build do Web em PRs e pushes.

**Criterios de aceitacao**
- Workflow em `.github/workflows/ci.yml`
- API roda restore/build/test
- Web roda install/build quando `apps/web/package.json` existir

### 3) Auth: registro e login (JWT)

**Descricao**
Endpoints para registro e login, retornando JWT.

**Criterios de aceitacao**
- `POST /auth/register` cria usuario
- `POST /auth/login` retorna JWT
- Senha com hash seguro

### 4) Perfil profissional (CRUD)

**Descricao**
CRUD do perfil do profissional autenticado.

**Criterios de aceitacao**
- `GET/PUT /me/profile`
- Persistencia em SQLite com migrations

### 5) Pagina publica por slug

**Descricao**
Publicar perfil e expor endpoint publico por slug.

**Criterios de aceitacao**
- Slug unico por perfil
- `GET /p/{slug}` retorna dados publicos
- Flag `isPublished` controlada pelo profissional

### 6) Personalizacao da pagina

**Descricao**
Tema, cores e secoes configuraveis via JSON no banco.

**Criterios de aceitacao**
- `PublicPageConfig` salva `theme`, `primaryColor`, `sectionsConfig`
- Dados retornam no endpoint publico
