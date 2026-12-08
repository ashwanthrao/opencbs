# Inventory: OpenCBS (current code)

Generated in stage 1 from the migration_inventory scan (read-only). Target stack: Java 21, Spring Boot.

## Source stack
- Language: C# (996 files, about 229k lines), SQL (74 files, about 28k lines, mostly test data and scripts), some CSS/HTML/JS (GUI), batch and PowerShell helpers.
- Platform: .NET Framework 3.5, Windows only. Solution: `Src/OpenCBS.sln`.
- Application type: core banking / microfinance system (clients, loans, savings, accounting, events, teller, reports). The GUI is a Windows Forms desktop application.
- Data access: hand-written ADO.NET with `System.Data.SqlClient` (SQL Server), stored procedures, no ORM.
- Remoting: a connection and user context layer (`ConnectionManager`, `Remoting`, `UserRemotingContext`) that hands out SQL connections per tenant (MD5 key) and a master/restore connection.
- Reports: Crystal Reports (CrystalDecisions assemblies), ZedGraph charts, ObjectListView grids.
- Configuration: `app.config` in 3 projects (Shared, GUI, ConnectionManager).
- Logging: log4net.

## Modules (with size, purpose and dependencies)

| # | Module (project) | Purpose | Files / lines | Depends on | Notes |
|---|---|---|---|---|---|
| 1 | OpenCBS.Enums | Enumerations shared everywhere | 57 / 2.3k | - | Easy: Java enums |
| 2 | OpenCBS.Stringifier | Turns domain values into text | 10 / 1.4k | - | Decimal math |
| 3 | OpenCBS.Shared | Settings, CSV, shared utilities, remote settings | 32 / 3.8k | Enums | Windows-specific code (6 files), log4net |
| 4 | OpenCBS.GUI.Restarter | Small WinForms app that restarts the GUI | 6 / 0.3k | Shared | Windows only, probably not migrated |
| 5 | OpenCBS.MultiLanguageRessources | Translated texts (.resx) | 10 / 0.9k | Shared | Becomes message bundles |
| 6 | OpenCBS.ExceptionsHandler | Business exception types and error codes (30 enums) | 46 / 4.7k | Enums, MultiLanguage, Shared | Becomes exception hierarchy |
| 7 | OpenCBS.CoreDomain | Domain model: clients, contracts, loans, savings, accounting, events | 279 / 32.1k | Enums, ExceptionsHandler, MultiLanguage, Shared | Largest domain core; 81 date-time and 36 decimal-math files |
| 8 | OpenCBS.Extensions | Extension methods and interfaces | 12 / 0.7k | CoreDomain, Enums | Reflection, Windows-only bits |
| 9 | OpenCBS.DatabaseConnection (ConnectionManager) | Connection handling per tenant and user context | 9 / 1.3k | CoreDomain, Shared | Remoting and SQL connection lifecycle; key to the DB layer |
| 10 | OpenCBS.Reports | Report generation (Crystal Reports) | 12 / 2.7k | DatabaseConnection, CoreDomain, Enums, ExceptionsHandler, Shared | Crystal Reports has no Java equivalent |
| 11 | OpenCBS.Manager | Data access layer: raw SQL and stored procedure calls per entity | 49 / 25.5k | DatabaseConnection, CoreDomain, Enums, Reports, Shared | 44 raw-SQL files, 3 stored-procedure files; largest data layer |
| 12 | OpenCBS.Services | Business services and rules (accounting, currencies, export, events) | 48 / 14.6k | DatabaseConnection, CoreDomain, Enums, ExceptionsHandler, Extensions, Manager, MultiLanguage, Reports, Shared | Core business logic; 15 raw-SQL files |
| 13 | OpenCBS.GUI | Windows Forms desktop client (screens, contracts, accounting, configuration, export) | 285 / 86.8k | CoreDomain, Enums, ExceptionsHandler, Extensions, GUI.Restarter, MultiLanguage, Reports, Services, Shared, Stringifier | Largest module; 158 Windows-specific files; 9 packages (Crystal, ObjectListView, ZedGraph, ...) |
| 14 | OpenCBS.Test | NUnit tests (CoreDomain, Manager, Services, Shared) + test database scripts | 235 / 80.4k (52k C#, 28k SQL) | almost all modules | 143 test files, the only tests in the repo |

Totals (excluding tooling): about 2,370 files, about 229k lines of C#.

## Migration order (from the scan)
Each level depends only on earlier levels.

1. OpenCBS.Enums, OpenCBS.Stringifier
2. OpenCBS.Shared
3. OpenCBS.GUI.Restarter, OpenCBS.MultiLanguageRessources
4. OpenCBS.ExceptionsHandler
5. OpenCBS.CoreDomain
6. OpenCBS.DatabaseConnection, OpenCBS.Extensions
7. OpenCBS.Reports
8. OpenCBS.Manager
9. OpenCBS.Services
10. OpenCBS.GUI, OpenCBS.Test

No module cycles were reported. Test project depends on almost everything, so it comes last.

## Database and data model
- SQL Server. Schema is created by `Sql/CreateDatabase_v13.5.0.0.sql`, then upgraded by about 70 `Database_Update_*` scripts (v1.1.0 up to v2.x), plus `AccountingRules.sql`, `DatabaseAccounts.sql`, `Add_all_missing_Events.sql` and test data in `Src/OpenCBS.Test/@Sql/Init.sql`.
- No migration framework (no Flyway/Liquibase, no migration folders). Schema versions are tracked by file name only.
- Data access is in OpenCBS.Manager (raw SQL in 44 files, 3 files with stored procedure calls) and in OpenCBS.Services (15 raw-SQL files). Entities are plain classes in CoreDomain (no ORM mapping).
- Stored procedures: about 27 references in the tests and 3 in Manager. Logic lives partly in the database.
- Multi-tenant: connections are chosen by a key; there is a master database, a restore connection and an attachments connection.

## Integrations and infrastructure
- Database: SQL Server (ADO.NET).
- Reports: Crystal Reports runtime (CrystalDecisions.*), SharpZipLib, Ionic.Zip (zip/export).
- Charts and grids: ZedGraph, ObjectListView (WinForms only).
- Logging: log4net.
- Remoting between the client and the server connection layer (.NET remoting-style context).
- Files: file system access for exports, CSV import/export, attachments stored in a separate database connection.
- Configuration: app.config files (connection strings, settings, remote settings).

## API and HTTP
- No controllers, routes or HTTP endpoints exist. The application is a desktop client talking to SQL Server directly.
- This means there are no existing API contracts to keep. The target needs a new API design (see decisions in stage 2).

## Background jobs
- None detected by the scan. Batch scripts exist only for build/test helpers.

## Tests
- OpenCBS.Test: 143 NUnit test files (152 classes), run against a SQL Server test database (`@Sql/Init.sql`).
- Other modules: no tests. Services, Manager, GUI and CoreDomain (the core of the business logic) have no tests apart from what OpenCBS.Test covers.

## Risks (from the scan flags)
- **Windows Forms GUI (158 files, 86.8k lines)**: no direct equivalent in Spring Boot. The GUI must be replaced by a web or API front end, or dropped. This is the largest decision for stage 2.
- **Crystal Reports**: no Java equivalent. Reports need a new engine (e.g. JasperReports, or HTML/PDF generation) and the report layouts must be rebuilt.
- **Raw SQL and stored procedures** (about 60 files in Manager and Services): SQL Server dialect must stay or move to a new access layer (Spring JDBC or JPA). Stored procedures may need to be ported or kept.
- **Date and time** (81 files in CoreDomain, 44 in GUI, 14 in Manager): time zones, date-only values and culture-dependent formats must match.
- **Decimal math** (about 36 files in CoreDomain, 27 in GUI, 8 in Manager): C# `decimal` vs. Java `BigDecimal`. Rounding modes and scales must be identical. Money is a high-risk area.
- **Reflection** (about 5 to 10 files spread over modules) and **events** (about 40 files): need an explicit replacement.
- **LINQ** (about 60 files): rewrite to Java streams.
- **Windows-only code** (about 170 files across modules, mostly GUI): drop, or move to a server-side equivalent.
- **Threading**: a few files in Reports and Services; check locking and background work.
- **Unsafe / native code** (about 5 files, Shared, Manager, GUI): P/Invoke or similar, needs a plain Java replacement.
- **Remoting context and multi-tenant connections**: the connection model must be redesigned for a stateless web application.
- **Test coverage**: only OpenCBS.Test covers the business logic. Modules Manager, Services, GUI, Reports and Stringifier have no test project. Characterization tests are needed before converting these modules.
- **Database schema evolution**: about 70 update scripts; the target must start from the current schema version.
- **Third-party licences and packages**: Crystal Reports, ZedGraph and ObjectListView are proprietary or Windows-specific; check replacements.

## Decisions from the stage 1 review
1. **UI:** the Windows Forms GUI is replaced by a React UI.
2. **Reports:** all reports are kept (none dropped).
3. **Database:** the latest SQL Server version is the target.
4. **OpenCBS.GUI.Restarter:** dropped (not migrated).
