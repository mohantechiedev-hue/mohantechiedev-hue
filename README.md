<!-- ============ HEADER BANNER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=230&section=header&text=Mohan%20G&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Junior%20C%23%20%2F%20.NET%20Backend%20Developer&descSize=22&descAlignY=58" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1100&color=7C5CFF&center=true&vCenter=true&width=760&height=45&lines=Building+secure+%26+scalable+REST+APIs;Concurrency-safe+checkout+%26+transactional+workflows;ASP.NET+Core+%7C+EF+Core+%7C+SQL+Server+%7C+Docker;861+automated+tests+and+counting;Open+to+Junior+.NET+Backend+roles" alt="Typing SVG" />

<br/>

<a href="https://www.linkedin.com/in/mohanmohan"><img src="https://img.shields.io/badge/LinkedIn-Let's%20Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:mhan99346@gmail.com"><img src="https://img.shields.io/badge/Gmail-Hire%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Status-Open%20to%20Work-2EA44F?style=for-the-badge&logo=target&logoColor=white" />
<img src="https://komarev.com/ghpvc/?username=mohantechiedev-hue&label=Profile%20Views&color=7C5CFF&style=for-the-badge" />

</div>

<br/>

## 👋 About Me

```csharp
public class Mohan : IBackendDeveloper
{
    public string Location   => "Chennai, India";
    public string Education  => "BCA (2025)";
    public string Focus      => "REST APIs · Transactions · Concurrency · Data Consistency";
    public string[] Stack    => ["C#", ".NET 10", "ASP.NET Core", "EF Core", "SQL Server"];
    public string Mindset    => "Make it work, make it right, make it tested.";
    public bool OpenToWork   => true;
}
```

- 🔭 Built **CommerceCore**, a full-stack e-commerce and order management system
- 🔐 I care about **security, data consistency and clean API design**
- 🧪 **861 automated tests** across backend, frontend and end-to-end
- 📍 Open to relocation and remote roles
- 📫 **mhan99346@gmail.com**

<br/>

## 🛠️ Tech Arsenal

<div align="center">

| Layer | Technologies |
|:--|:--|
| **Backend** | ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white) ![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-5C2D91?style=flat-square&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![LINQ](https://img.shields.io/badge/LINQ-512BD4?style=flat-square) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) |
| **Database** | ![SQL Server](https://img.shields.io/badge/SQL%20Server%202022-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat-square) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Testing** | ![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white) |

</div>

**Core concepts:** `REST API design` · `SOLID` · `Dependency Injection` · `Clean Architecture` · `Repository & Unit of Work` · `Async/Await` · `JWT & RBAC` · `Transactions` · `Concurrency Control`

<br/>

## 🚀 Featured Project: CommerceCore

> **A full-stack e-commerce and order management system, built as a modular monolith.**
> Designed around one hard problem: *many customers buying the last item at the same time.*

<div align="center">

| 🧱 Backend | 🎨 Frontend | 🐳 DevOps | 📖 Docs |
|:--:|:--:|:--:|:--:|
| .NET 10, ASP.NET Core Web API, EF Core 10, SQL Server 2022 | React, TypeScript, Vite | Docker Compose, Caddy, GitHub Actions CI | Swagger / OpenAPI, health and readiness endpoints |

</div>

### 🔒 How checkout stays correct under concurrency

```mermaid
flowchart LR
    A([Checkout request]) --> B[SemaphoreSlim<br/>coordinates checkout]
    B --> C[Begin SQL transaction]
    C --> D[Atomic conditional<br/>stock deduction<br/>UPDLOCK / ROWLOCK]
    D -->|Stock available| E[Create order +<br/>update inventory]
    D -->|Insufficient stock| F[/HTTP 409 Conflict/]
    E --> G([Commit: order and stock stay consistent])
    F --> H([Rollback: nothing changes])
```

### ✨ Engineering highlights

| | Feature | What it does |
|:--:|:--|:--|
| 🔒 | **Concurrency-safe checkout** | `SemaphoreSlim` coordination, SQL Server `UPDLOCK` / `ROWLOCK` hints and atomic conditional stock deduction prevent overselling |
| 🧾 | **Transactional checkout** | Order creation and inventory updates succeed or fail together, keeping the database consistent |
| ⚠️ | **Clear failure handling** | Insufficient stock returns **HTTP 409 Conflict** |
| 🔑 | **Authentication and roles** | JWT with refresh-token handling, plus role-based access for Guest, Customer, Staff and Admin |
| 🖼️ | **Image uploads** | Validation and storage for product images |
| 🩺 | **Production touches** | Health and readiness endpoints, Caddy reverse proxy, full-stack Docker Compose setup |

### ✅ Quality you can verify

<div align="center">

| 🧪 Backend (xUnit) | 🧪 Frontend (Vitest) | 🎭 End-to-end (Playwright) | 🏗️ Build |
|:--:|:--:|:--:|:--:|
| **282** passing | **491** passing | **88** passing | **0** warnings |

</div>

<div align="center">

### 👉 [**View CommerceCore on GitHub**](https://github.com/mohantechiedev-hue?tab=repositories) <!-- Replace with your CommerceCore repo URL -->

</div>

<br/>

## 📊 GitHub Analytics

<div align="center">

<img height="175" src="https://github-readme-stats.vercel.app/api?username=mohantechiedev-hue&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mohantechiedev-hue&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=mohantechiedev-hue&theme=tokyonight&hide_border=true" />

<img src="https://github-profile-trophy.vercel.app/?username=mohantechiedev-hue&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" />

</div>

<br/>

## 🎯 Currently

| | |
|:--|:--|
| 🌱 **Learning** | Clean Architecture, SQL performance tuning, Azure deployment |
| 🔨 **Building** | More backend projects with a focus on scalability |
| 💼 **Looking for** | A Junior .NET Backend Developer role where I can learn from senior engineers and ship real features |

<details>
<summary><b>💡 What I can bring to your team</b></summary>
<br/>

- I design APIs around **data correctness first**: transactions, locking and clear error responses.
- I **write tests alongside features**, from unit tests to browser-level end-to-end flows.
- I'm comfortable with the full workflow: **code → container → CI → docs**.
- I pick up new tools fast and explain my design decisions clearly.

</details>

<br/>

<div align="center">

### 🤝 Let's build something great together

<a href="https://www.linkedin.com/in/mohanmohan"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:mhan99346@gmail.com"><img src="https://img.shields.io/badge/Send%20an%20Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%" />

</div>
