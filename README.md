# WebRoom

Plataforma para profissionais autônomos criarem e operarem seus próprios escritórios virtuais, com perfil público, agenda, pagamento e atendimento online.

## Estrutura do repositório

- `apps/api` - ASP.NET Core Web API (MVP)
- `apps/web` - Angular SPA (MVP)
- `docs` - documentação e backlog inicial

## Requisitos locais

- .NET SDK 10
- Node.js 20+ e npm 10+ (para o frontend)

## Como rodar (API)

```powershell
dotnet restore
dotnet build
dotnet test
dotnet run --project apps/api/Webroom.Api.csproj
```

## Como rodar (Web)

O frontend ainda nao foi scaffoldado porque Node.js nao estava disponivel no ambiente de bootstrap. Para inicializar:

```powershell
cd apps/web
npx -y @angular/cli new web --skip-git --routing --style=scss --directory .
```

Depois:

```powershell
npm install
npm start
```

## CI

Pipeline em `.github/workflows/ci.yml` faz build/test do API e build do Angular quando `apps/web/package.json` existir.
