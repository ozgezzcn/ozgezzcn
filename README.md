<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Özgenur Özcan, Software Engineer, C# and .NET backend" src="assets/header-light.svg" width="100%">
</picture>

<p align="center"><a href="https://ozgenurozcan.com"><b>Explore my portfolio →</b></a> &nbsp;·&nbsp; <a href="https://ozgenurozcan.com/#lab">Engineering Lab</a> &nbsp;·&nbsp; <a href="https://ozgenurozcan.com/#work-studies">Case studies</a></p>

Software engineer with 4+ years of experience in C# and .NET, building cybersecurity products. Mostly backend: Web APIs, event-driven services and the SDKs other teams build on, with full-stack work in Blazor.

### Featured .NET project: TelemGrid

<p align="center">
  <a href="https://github.com/ozgezzcn/telemgrid-showcase"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozgezzcn/telemgrid-showcase/main/docs/screenshots/03-field-discovery-dark.png"><img alt="TelemGrid Logs Explorer: severity histogram, field discovery with exact counts and structured log results (synthetic data)" src="https://raw.githubusercontent.com/ozgezzcn/telemgrid-showcase/main/docs/screenshots/02-logs-explorer-light.png" width="860"></picture></a>
</p>

**[TelemGrid](https://github.com/ozgezzcn/telemgrid-showcase)**: a self-hosted observability and security analytics platform for logs, metrics, traces, detection rules mapped to MITRE ATT&CK, incidents and explainable statistical anomaly signals.
- **Stack:** C#, .NET 10 and ASP.NET Core, NATS JetStream, OpenSearch, PostgreSQL, React and TypeScript.
- **Pipeline:** at-least-once ingest with idempotent indexing, bounded retries and a dead-letter queue.
- **Access:** multi-tenant isolation and role-based access enforced on the server.
- **Status:** personal project, v0.3.0 release candidate; not deployed to production, synthetic data only. The source code is private.

[Showcase](https://github.com/ozgezzcn/telemgrid-showcase) · [Case study and demo video](https://ozgenurozcan.com/work/telemgrid/) · [Vaka çalışması (TR)](https://ozgenurozcan.com/tr/work/telemgrid/)

### Engineering studies

- **[Engineering Lab](https://ozgenurozcan.com/#lab)**: a partitioned event pipeline that runs in your browser. Break it with the controls and watch how it recovers.
- **[Event-driven alert processing](https://ozgenurozcan.com/work/event-driven-alert-processing/)** (proof of concept): .NET 10 workers on NATS JetStream with explicit acknowledgement, failover, bounded retries and a dead-letter queue. In the one worker-failure scenario that was tested (20,000 events), no alert was lost or duplicated. The result describes that test run, not a general guarantee.
- **[Hybrid cloud UI architecture](https://ozgenurozcan.com/work/hybrid-cloud-ui-architecture/)** (proof of concept): a measured Blazor WebAssembly prototype calling on-premises ASP.NET Core APIs, to weigh security, versioning and Azure cost.
- **[Mini Kibana](https://ozgenurozcan.com/work/mini-kibana/)** and **[SIEM frontend](https://ozgenurozcan.com/work/siem-frontend/)**: log search and aggregation in Blazor over Elasticsearch, and security-event views in React.

### Featured projects

Offline-first side projects built with React Native, Expo, TypeScript and SQLite. Each runs in the browser.

<table>
  <tr>
    <th width="33%">Keşfiyat</th>
    <th width="33%">Walio</th>
    <th width="33%">Kelmino</th>
  </tr>
  <tr>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozgezzcn/kesfiyat/main/docs/images/dashboard-dark.jpg"><img alt="Keşfiyat: home screen with pending payments and today's jobs" src="https://raw.githubusercontent.com/ozgezzcn/kesfiyat/main/docs/images/dashboard-light.jpg" width="60%"></picture></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozgezzcn/walio/main/docs/media/dashboard-dark.png"><img alt="Walio: monthly budget screen" src="https://raw.githubusercontent.com/ozgezzcn/walio/main/docs/media/dashboard-light.png" width="60%"></picture></td>
    <td align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ozgezzcn/kelmino/main/docs/images/home-dark-turkish-ui.png"><img alt="Kelmino: home screen with the daily word" src="https://raw.githubusercontent.com/ozgezzcn/kelmino/main/docs/images/home-light.png" width="60%"></picture></td>
  </tr>
</table>

**[Keşfiyat](https://github.com/ozgezzcn/kesfiyat)**: measurements, quotes and payments for tradespeople. Money is stored as integers (kuruş) and rates in basis points, so totals never drift through floating-point rounding. [Demo](https://kesfiyat.ozgenurozcan.com) · [Case study](https://ozgenurozcan.com/work/kesfiyat/)

**[Walio](https://github.com/ozgezzcn/walio)**: monthly budgeting and expense tracking. Dependencies point one way, from app to features to data to domain, and an ESLint rule enforces it. [Demo](https://walio.ozgenurozcan.com) · [Case study](https://ozgenurozcan.com/work/walio/)

**[Kelmino](https://github.com/ozgezzcn/kelmino)**: a daily word puzzle in English and Turkish. The game engine is plain TypeScript with no UI dependencies, and each database migration runs in a transaction. [Demo](https://kelmino.ozgenurozcan.com) · [Case study](https://ozgenurozcan.com/work/kelmino/)

### Experience

**Karmasis · Software Engineer · Dec 2023 – Dec 2026.** Infraskope (SIEM) and Dataskope (database activity monitoring). Migrated WPF / .NET Framework modules to a .NET 10 modular monolith (ASP.NET Core, Blazor, EF Core, SQL Server), owning delivery from API design to production release. Moved the event-processing pipeline to .NET 8, improved its Kafka and Elasticsearch integrations, and wrote core service clients for a reusable .NET SDK distributed via NuGet.

**Aras Elektrik Dağıtım · Software Engineer · Jun 2022 – Dec 2023.** .NET backend and data processing for time and attendance, inventory and logistics systems.

**Stack:** C#, .NET 8 / 10, .NET Framework, ASP.NET Core Web API, Blazor, WPF, EF Core, SQL Server, Elasticsearch, Kafka, Docker, Azure DevOps CI/CD, xUnit

Representative model for illustration only. It is not the architecture of Infraskope, Dataskope or any other company product.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
    <img alt="Representative model, not a product architecture. Request path: .NET SDK, ASP.NET Core Web API, EF Core, SQL Server. Event path: collectors, Kafka, .NET consumers, Elasticsearch." src="assets/architecture-light.svg" width="460">
  </picture>
</p>

---

[Portfolio](https://ozgenurozcan.com) · [LinkedIn](https://www.linkedin.com/in/ozgezzcn/) · Ankara, Türkiye
