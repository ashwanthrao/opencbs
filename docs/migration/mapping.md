# Migration mapping: OpenCBS to Java 21 / Spring Boot + React

Status: draft for review (stage 2). Source facts: `docs/migration/inventory.md`.

## 1. Target stack and versions

| Area | Choice | Version |
|---|---|---|
| Language | Java | 21 (LTS) |
| Backend framework | Spring Boot | latest 3.5.x patch when M1 starts |
| Build tool | Maven (wrapper `mvnw`) | latest 3.9.x |
| Database | Microsoft SQL Server | latest (2022 or newer) |
| DB driver | Microsoft JDBC Driver for SQL Server (`mssql-jdbc`) | latest 12.x |
| Data access | Spring `JdbcClient` (Spring JDBC), raw SQL and stored procedures | from Spring Boot |
| Schema migrations | Flyway, baselined at the current schema version | latest Flyway from Spring Boot |
| Validation | Jakarta Bean Validation (Hibernate Validator) | from Spring Boot |
| Mapping | MapStruct | latest 1.6.x |
| Logging | SLF4J API with Logback | from Spring Boot |
| Security | Spring Security, JWT (stateless) | from Spring Boot |
| Reports | JasperReports (PDF and Excel export) | latest 6.x / 7.x |
| Testing (backend) | JUnit 5, Mockito, AssertJ, Testcontainers (SQL Server), Spring Boot Test | from Spring Boot |
| Frontend | React 19, TypeScript, Vite | React 19.x, Vite latest |
| Runtime for frontend tooling | Node.js | 22 LTS |
| UI components | shadcn/ui (Tailwind CSS, Radix UI), lucide-react icons | latest |
| Routing | React Router | latest 7.x |
| Data fetching | TanStack Query | latest 5.x |
| Forms | react-hook-form with zod | latest |
| Charts | Recharts | latest |
| Frontend tests | Vitest, React Testing Library, Playwright (end-to-end) | latest |

Decimal and money: `java.math.BigDecimal` only, never `double` or `float`.

## 2. Folder and package structure

Everything new goes into a new folder `new/` next to `Src/`. The `Src/` folder is not changed until the switch-over story.

```
new/
  backend/                      Spring Boot application (Maven)
    pom.xml
    src/main/java/org/opencbs/
      OpenCbsApplication.java
      enums/                    <- OpenCBS.Enums (+ Stringifier helpers in text/)
      shared/                   <- OpenCBS.Shared (settings, csv, utilities)
      text/                     <- OpenCBS.Stringifier
      i18n/                     <- OpenCBS.MultiLanguageRessources (message bundles)
      exceptions/               <- OpenCBS.ExceptionsHandler (error codes, business exceptions)
      domain/                   <- OpenCBS.CoreDomain (+ OpenCBS.Extensions helpers)
        accounting/ clients/ contracts/ events/ ...   (same grouping as the C# namespaces)
      persistence/              <- OpenCBS.DatabaseConnection and OpenCBS.Manager (data access)
        <entity>/               one repository per aggregate (e.g. ClientRepository)
      services/                 <- OpenCBS.Services (business logic, rules, accounting)
      reports/                  <- OpenCBS.Reports (JasperReports templates in resources/reports/)
      security/                 <- authentication, JWT, users, roles
      api/                      REST controllers (/api/v1) and DTOs
        error/                  problem details handler
      config/                   Spring configuration, properties, data source
    src/main/resources/
      application.yml
      db/migration/             Flyway scripts (V1__baseline.sql, then new scripts)
      reports/                  JasperReports .jrxml templates
      messages/                 message bundles (i18n)
    src/test/java/org/opencbs/  mirrors the main packages
      integration/              Testcontainers SQL Server tests

  frontend/                     React application (Vite)
    package.json
    src/
      app/                      app shell (layout, sidebar, top bar), routes, providers
      features/                 one folder per business area (clients, loans, savings, accounting, ...)
        <feature>/api.ts        API calls (TanStack Query hooks)
        <feature>/pages/        screens
        <feature>/components/   feature components
      components/ui/            shadcn/ui components (generated)
      components/               shared components (data table, form fields, page header)
      lib/                      API client, formatters (money, dates), utilities
    tests/                      Playwright end-to-end tests
```

Rules:
- Java packages mirror the C# namespaces without the `OpenCBS.` prefix, lower case.
- Backend is one Maven project (not multi-module) to keep the setup simple. A split can be decided later.
- Each migration story lands in the package it names in its "Target" line.

## 3. Concept mapping table

| Source (C# / .NET 3.5 / WinForms) | Target (Java 21 / Spring Boot / React) |
|---|---|
| WinForms form (`Form`, `UserControl`) | React page (`features/<x>/pages`) and reusable components |
| Crystal Reports `.rpt` | JasperReports `.jrxml` template + Java data source |
| `Remoting` / `UserRemotingContext` per user | Stateless request with JWT; user and tenant come from the security context |
| `ConnectionManager` / `SqlConnection` per tenant key (MD5) | Spring `DataSource` configured in `application.yml` (one per database); no connection objects in business code |
| `SqlConnection` + `SqlCommand` raw SQL | `JdbcClient` with named parameters (`:name`), SQL kept in the repository class or in resource files |
| Stored procedure call (`SqlCommand` CommandType.StoredProcedure) | `JdbcClient` call to the same procedure (or `SimpleJdbcCall` when output parameters are needed); keep the procedure in SQL Server |
| `DataSet` / `DataTable` | `List<record>` or DTO objects (`RowMapper`) |
| Domain entity classes (plain C# classes) | Java classes (records where immutable, otherwise classes with getters) |
| `enum` (Enums project) | Java `enum`; store the same numeric or string codes in the DB |
| Interfaces (`IConnectionManager`, service interfaces) | Java interfaces only where there are two implementations or a test seam is needed; otherwise concrete classes |
| Dependency injection by hand (static accessors, `GeneralSqlConnection`) | Constructor injection with `@Service`, `@Repository`, `@Component` |
| Static helper classes and extension methods | Utility classes with static methods; no reflection-based helpers |
| Business exception classes (`ExceptionsHandler`) | Unchecked exception hierarchy (`OpenCbsException` with an error code); mapped to problem details |
| `try/catch` in UI with message boxes | `@ControllerAdvice` maps exceptions to HTTP status and problem details; UI shows toast |
| LINQ queries | Java Streams (in memory) or SQL `WHERE`/`ORDER BY` (preferred for data queries) |
| `async` / `Task` / `BackgroundWorker` / threads | `@Async` or `CompletableFuture` when needed; virtual threads (Java 21) for blocking I/O if needed |
| Events (`event`, delegates) | Spring application events (`ApplicationEventPublisher`) or direct calls, decided per module |
| `app.config` / `*.Settings` | `application.yml` with `@ConfigurationProperties` records; secrets from environment variables |
| log4net | SLF4J `Logger` (Logback configuration in `logback-spring.xml`) |
| Resources `.resx` (MultiLanguage) | Message bundles `messages_<lang>.properties`; keys kept identical |
| NUnit `[Test]`, `[SetUp]`, `[TearDown]` | JUnit 5 `@Test`, `@BeforeEach`, `@AfterEach` |
| NUnit mocks (`nunit.mocks`) | Mockito |
| Test SQL data (`@Sql/Init.sql`) | Flyway migration or SQL script loaded by Testcontainers (`@Sql` in Spring tests) |
| Authorization checks in GUI (`if user.HasRight(...)`) | Spring Security method or URL rules (`@PreAuthorize`) using the same rights |
| Windows file dialogs, export to file | Browser download of the generated file (CSV, PDF, Excel) |
| Date formats in GUI (culture-dependent) | ISO 8601 in API; formatting in the UI with the user's locale |
| ObjectListView grid | shadcn/ui data table (TanStack Table) with sorting, filtering and pagination |
| ZedGraph chart | Recharts |

## 4. Dependency mapping

| Source package / assembly | Used by | Target | Plan |
|---|---|---|---|
| System.Data.SqlClient (ADO.NET) | ConnectionManager, Manager, Services | Microsoft JDBC Driver + Spring JDBC (`JdbcClient`) | Replace |
| log4net | Shared, DatabaseConnection | SLF4J + Logback | Replace |
| CrystalDecisions.CrystalReports.Engine | Services, Reports, GUI | JasperReports | Replace; rebuild each report layout as `.jrxml` |
| CrystalDecisions.Shared | Services, Reports, GUI | JasperReports (data types) | Replace with the report data classes |
| CrystalDecisions.Windows.Forms | Reports, GUI | none (WinForms viewer) | No equivalent; dropped with the GUI. Viewing is done in the browser (PDF viewer) |
| CrystalDecisions.Enterprise.Framework / InfoStore / ReportSource | GUI | none | No equivalent; dropped with the GUI |
| ICSharpCode.SharpZipLib | Reports | `java.util.zip` (JDK) or Apache Commons Compress | Replace |
| Ionic.Zip | Manager | `java.util.zip` (JDK) | Replace |
| ObjectListView | GUI | shadcn/ui data table (React) | Replace in the UI |
| ZedGraph | GUI | Recharts (React) | Replace in the UI |
| stdole | GUI | none (COM interop type library) | No equivalent; dropped |
| nunit.framework | Test | JUnit 5 | Replace |
| nunit.mocks | Test | Mockito | Replace |
| OpenCBS.GUI.Restarter (project) | GUI | none | Dropped (decision) |

## 5. Conventions for the new code

Naming
- Java: classes `PascalCase`, methods and fields `camelCase`, constants `UPPER_SNAKE_CASE`, packages lower case.
- Database: keep the existing table, column and procedure names as they are (no renaming during the migration). Map them explicitly in SQL.
- REST paths: plural nouns, lower case, kebab case (`/api/v1/loan-contracts`).
- JSON fields: camelCase; dates as ISO 8601 (`2026-12-07`, `2026-12-07T10:15:30Z`); money as decimal strings (`"1234.56"`), never floats.
- React: components `PascalCase.tsx`, hooks `useX.ts`, one feature per folder under `features/`.

Error handling
- Backend throws `OpenCbsException` (or a subclass) with a stable error code taken from the old `ExceptionsHandler` enum values.
- The API returns RFC 7807 problem details: `type`, `title`, `status`, `detail`, `code`.
- Validation errors return HTTP 400 with a list of field errors.
- Not found: 404; conflict or business rule violation: 409 or 422 (decided per error code in the story; the mapping is written in the story notes).
- No stack traces or SQL text in API responses.

Logging
- SLF4J logger per class. Log business events at INFO, rule violations at WARN, unexpected errors at ERROR with the exception.
- Never log passwords, tokens or full personal data.

Configuration
- `application.yml` with profiles `dev`, `test`, `prod`. Secrets only from environment variables.
- Configuration values typed with `@ConfigurationProperties` records.

Idiomatic style
- Constructor injection; no field injection; no static state.
- Prefer records for DTOs and value objects; `Optional` only for return values, not fields or parameters.
- Use SQL for filtering, sorting and aggregates; use Java only for rules that are easier to test in code.
- Use `BigDecimal` with explicit scale and rounding mode everywhere money is involved (see section 6).
- Each controller method has a test with MockMvc; each repository query has a Testcontainers test.
- Do not translate line by line: rebuild the logic with the same behaviour, cleanly.

Frontend
- Use shadcn/ui components only; no raw HTML form controls.
- Every screen: app shell, page header with title and primary action, loading skeleton, empty state, error state, form validation messages, confirmation for destructive actions, toast on success.
- Money and dates formatted through `lib/formatters.ts`, one place only.

## 6. Behaviour that differs between the stacks, and how to keep it the same

| Topic | Current (C# / .NET 3.5 / SQL Server) | Target (Java / Spring) | How we keep the same behaviour |
|---|---|---|---|
| Decimal numbers | `decimal` (28 to 29 digits). `Math.Round` defaults to banker's rounding (`MidpointRounding.ToEven`); `MidpointRounding.AwayFromZero` is an explicit choice | `BigDecimal` with explicit `RoundingMode` (no default) | Find every `Math.Round` and rounding call in the source; write the same `RoundingMode` (ToEven = `HALF_EVEN`, AwayFromZero = `HALF_UP`) and the same scale; test with the old values |
| Decimal division | `decimal` division keeps up to 28 digits | `BigDecimal.divide` needs a scale and mode | Use an explicit scale and mode per calculation, taken from the source; characterization tests on interest and fee calculations |
| Money in SQL | `money` or `decimal(19,4)` columns | `BigDecimal` mapped from `DECIMAL` | Keep the SQL column types; map with the same scale; never round in the database and in Java both |
| Dates and times | `DateTime` (no time zone, kind may be Local, Utc or Unspecified) | `LocalDate` (dates), `LocalDateTime` or `Instant` (timestamps) | Decide per column: business dates as `LocalDate`; timestamps stored as in the database (SQL Server `datetime2` is local time without zone). Document the server time zone in the story |
| Date arithmetic | `AddMonths`, `AddDays`, end-of-month rules in the source | `plusMonths`, `plusDays` (end-of-month handling differs in edge cases) | Check the source's month-end rule; write characterization tests for 28th to 31st of month dates |
| Null handling | `null` strings and `DBNull.Value` | `null` and `Optional` in APIs only | Convert `DBNull` to `null` in one place (repository mapping); keep SQL `NULL` vs empty string distinctions |
| String comparison | Culture-sensitive comparisons unless `Ordinal` is used; SQL collation decides `=` and `ORDER BY` | `String.equals` is ordinal; `Collator` is culture-sensitive | Compare in SQL with the database collation where the old code did; use `equalsIgnoreCase` only where the source used `OrdinalIgnoreCase` |
| String case | `ToUpper()` / `ToLower()` use the current culture | `toUpperCase(Locale.ROOT)` | Use `Locale.ROOT` for technical values, the user locale only for display |
| JSON serialization | Not applicable (no API today) | Jackson, camelCase, ISO dates, decimals as strings | Defined in the API contract (section 8 decisions) |
| Integer overflow | `int` and `long` wrap silently unless `checked` | `int` and `long` wrap silently unless `Math.addExact` etc. | Use `Math.*Exact` where the source relied on overflow exceptions; use `long` for counters that can grow large |
| Collection ordering | `Dictionary` and `HashSet` have no guaranteed order | `HashMap` and `HashSet` have no guaranteed order; `LinkedHashMap` keeps insertion order | Every list shown to the user gets an explicit `ORDER BY` in SQL; never rely on in-memory order |
| Exceptions | Unchecked exceptions; many `try/catch` blocks in GUI | Unchecked exceptions with error codes; central handler | Map each source exception type to one error code; keep the same messages (translated) |
| Transactions | `SqlTransaction` per operation in the connection layer | `@Transactional` per service method | Same transaction boundaries as the source for each business operation |
| Stored procedures | Called with `SqlCommand` | Called with `JdbcClient` | Keep the procedure; test its output with the same input |
| Case-sensitive names | C# is case-sensitive; SQL Server default collation is not | Java is case-sensitive | Keep SQL identifiers exactly as in the scripts |

## 7. How equivalence is proven

1. **Ported tests:** every NUnit test in `Src/OpenCBS.Test` that covers a converted class is ported to JUnit 5 in the same story. The ported test must pass with the same expected values.
2. **Characterization tests:** for modules without tests (Manager, Services, Reports, Stringifier), write tests that record the current output for fixed inputs (run the old code once, store the expected values in the test). These run in the story before the code is converted, against the old behaviour.
3. **Database tests:** each repository query runs against SQL Server in Testcontainers, using the current schema (Flyway baseline) and the test data from `@Sql/Init.sql`.
4. **Money and date tests:** a table of edge cases (rounding halves, negative amounts, month ends, leap years, time zone boundaries) for every calculation that uses decimals or dates.
5. **API examples:** for each endpoint, a recorded request and response example in the story, checked by a test.
6. **Reports:** each report is generated with the same fixed data in the old and new system; PDF output is compared by values (text and totals), not by pixels.
7. **End to end (last stories):** a Playwright suite covers the main flows (create client, open loan, repay, close, reports) against the new system with the same test data.

A story is done only when its tests pass and its acceptance criteria are checked.

## 8. Decisions and assumptions

Decisions (from the user)
- The Windows Forms GUI is replaced by a React UI.
- All reports are kept (migrated to JasperReports).
- Target database: latest SQL Server; the existing schema is kept (no schema redesign during the migration).
- `OpenCBS.GUI.Restarter` is dropped.
- New code goes into a new folder `new/` next to `Src/` (`new/backend`, `new/frontend`).
- Migration is done module by module, in the migration order from the inventory.
- New REST API under `/api/v1`, camelCase JSON, ISO 8601 dates, money as decimal strings, RFC 7807 errors.
- Library choices in section 1 (accepted defaults).

Assumptions (to be confirmed when they matter)
- Authentication: users and password hashes stay in the existing tables; JWT replaces the remoting context. Password hash algorithm of the old system must be checked in the first auth story and kept working (or users reset their password once).
- Multi-tenant: the old code picks a connection by a key (MD5 of a connection name). The new system uses one configured database per deployment unless the characterization shows multiple tenants are used at runtime. To be checked in M-stories for `ConnectionManager`.
- Time zone: the server time zone of the old deployment is kept; timestamps stored as in the database.
- Report layouts are rebuilt from the Crystal Reports definitions; the first report story decides the template structure.
- The old tests in `OpenCBS.Test` depend on a SQL Server test database; the new tests use Testcontainers instead.
- Business rules are not changed; new features are not part of the migration (new feature requests are handled as separate enhancement issues).
- The migration uses the current database schema version (latest `Database_Update_*` applied). Flyway baselines that version.
