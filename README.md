# André Melo

**Full-stack developer · .NET, Angular, TypeScript · Itajaí, Brazil**

Open to full-stack .NET / Angular roles, remote or in Itajaí / SC.

[Portfolio](https://andremelo.me/en) · [LinkedIn](https://www.linkedin.com/in/andre-de-melo/) · [Contact](https://andremelo.me/en#contact)

I build back ends and the Angular front ends on top of them, and I care about making them fast and keeping them easy to change.

- **Cut API response times by up to 10×** at Seons by tuning Yii2 queries and models: indexes, no more N+1 queries, loading only the relations needed, and caching.
- **Built an AI workflow (GPT-4o-mini) that automates quotation requests received by email** at Skychart, with C#, MailKit and SQL Server.
- **Published seven .NET packages on NuGet**, with nearly 3,000 downloads in total.

## Featured work

### [Cartly](https://github.com/andregabrielmelo/cartly)

Shared shopping lists: items with a quantity, unit and price, the list's total and what's already in the cart, and invitations to edit the same list together. Clean Architecture .NET API (FastEndpoints, EF Core, PostgreSQL), Angular front end, run by .NET Aspire and deployed with Docker. It has exact money handling, optimistic concurrency with ETags and six test suites.

[Live app](https://cartly.andremelo.me) · [API reference](https://cartly.andremelo.me/api/scalar/v1) · [48 architecture decision records](https://github.com/andregabrielmelo/cartly/tree/main/docs/content/architecture-decisions)

### .NET + Angular + Aspire templates

GitHub templates for starting full-stack projects with the groundwork already wired end to end.

- [**dotnet-angular-aspire-template-simple**](https://github.com/andregabrielmelo/dotnet-angular-aspire-template-simple) ([docs](https://andregabrielmelo.github.io/dotnet-angular-aspire-template-simple/)): ASP.NET Core Identity sign-in, accounts, permissions, rate limiting, Redis caching, email, tests and CI.
- [**dotnet-angular-aspire-template**](https://github.com/andregabrielmelo/dotnet-angular-aspire-template): the full version, which adds Keycloak with a backend for frontend, background jobs, a transactional outbox, auditing and file storage.

### [.NET libraries on NuGet](https://www.nuget.org/profiles/redakas)

Extracted from the templates and Cartly, with automated CI and versioning.

| Package | What it does |
| --- | --- |
| [Redakas.SharedKernel](https://github.com/andregabrielmelo/Redakas.SharedKernel) | Entities, aggregate roots, value objects, domain exceptions and events |
| [Redakas.Results](https://github.com/andregabrielmelo/Redakas.Results) | `Result` and `Result<T>` as C# unions, with no dependencies |
| [Redakas.ValueObjects](https://github.com/andregabrielmelo/Redakas.ValueObjects) | `Money`, `Quantity` and `ExchangeRate`, exact to each currency's minor units |
| [Redakas.Enumerations](https://github.com/andregabrielmelo/Redakas.Enumerations) | Currencies (ISO 4217) and measurement units as smart enums |
| [Redakas.EntityFrameworkCore](https://github.com/andregabrielmelo/Redakas.EntityFrameworkCore) | EF Core interceptors for timestamps, versions and domain events |
| [Redakas.Mediator](https://github.com/andregabrielmelo/Redakas.Mediator) | Logging and HybridCache caching behaviors for Mediator |
| [Redakas.Graphs](https://github.com/andregabrielmelo/Graphs) | Graphs, search and coloring algorithms, built with [JordanLippert](https://github.com/JordanLippert) |

### TypeScript tooling

[@redakas/eslint-config](https://github.com/andregabrielmelo/redakas-eslint-config), [@redakas/tsconfig](https://github.com/andregabrielmelo/redakas-tsconfig) and [@redakas/prettier-config](https://github.com/andregabrielmelo/redakas-prettier-config) on npm: strict, type-aware ESLint, strict TypeScript and Prettier for TypeScript and Angular projects. Every repository's CI runs on the reusable GitHub Actions in [workflows](https://github.com/andregabrielmelo/workflows).

## Stack

**Primary:** C# / .NET (FastEndpoints, EF Core, .NET Aspire), Angular, TypeScript, PHP / Yii2, PostgreSQL, MariaDB, SQL Server, Docker, GitHub Actions

**Familiar:** Redis, Laravel, NestJS, React / Next.js, Python, xUnit, PHPUnit, Jest, Linux

## Stats

<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height="175" align="center" alt="André's GitHub stats" src="https://github-readme-stats-8q8m.vercel.app/api?username=andregabrielmelo&show_icons=true&theme=dark" />
</a>
<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height="175" align="center" alt="André's most used languages" src="https://github-readme-stats-8q8m.vercel.app/api/top-langs/?username=andregabrielmelo&theme=dark&layout=compact" />
</a>

## Off the clock

Age of Empires II, Factorio, and reading.
