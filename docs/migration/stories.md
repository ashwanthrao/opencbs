# Migration stories: OpenCBS to Java 21 / Spring Boot + React

Status: approved list, not yet created as GitHub issues (token lacked issue permission).
Plan: `docs/migration/mapping.md`. Inventory: `docs/migration/inventory.md`.
Each story is converted in its own chat (Git > Issues > open the issue > "Work on this in AI Chat"), in order.

Labels for later issue creation: `migration` plus one area label (foundation, database, shared, domain, persistence, security, services, reports, ui, e2e, switch-over).

---

### M1: Set up the new projects and conventions
**Goal:** Create `new/backend` (Spring Boot, Maven) and `new/frontend` (React, Vite) so every later story builds, runs and tests the same way. This comes first because all other stories depend on it.
**Source:** none (conventions from `docs/migration/mapping.md`)
**Target:** `new/backend`, `new/frontend`
**Acceptance criteria:**
- [ ] Given a clean checkout, when `mvnw verify` and the frontend build run, then both succeed and a sample health endpoint answers.
- [ ] Given the `dev` profile, when the app starts, then it connects to a SQL Server in Testcontainers and the configuration comes from `application.yml` with secrets from environment variables.
- [ ] Given the mapping conventions, when a sample controller and test are added, then they follow the naming, error and logging rules in `mapping.md`.
**Data model:** none
**Notes:** Includes the run and test commands in the story notes. No business code.
**Estimate:** M

### M2: Database baseline and schema migrations
**Goal:** Turn the current SQL Server schema (`CreateDatabase_v13.5.0.0.sql` plus about 70 `Database_Update_*` scripts) into one Flyway baseline, so the new system starts from the current schema.
**Source:** `Sql/` (all scripts), `Src/OpenCBS.Test/@Sql/Init.sql`
**Target:** `new/backend/src/main/resources/db/migration`, Testcontainers setup
**Acceptance criteria:**
- [ ] Given the old scripts applied in order to an empty SQL Server, when the Flyway baseline runs on an empty server, then the resulting schema matches the old one (table, column, index and procedure comparison).
- [ ] Given `Init.sql`, when the test data loads, then the same test data is present and the old row counts match.
- [ ] Given the baseline, when the stored procedures are listed, then every procedure the code calls exists unchanged.
**Data model:** all tables (see scripts); no renaming.
**Notes:** Decide with the user where the new scripts start (suggested: V1 baseline = the schema after the last `Database_Update`). Stored procedures stay in the database.
**Estimate:** M

### M3: Enums, Stringifier and shared utilities
**Goal:** Convert the shared base: enumerations, the text formatter and the settings/CSV/utility classes, which every other module uses.
**Source:** `Src/OpenCBS.Enums`, `Src/OpenCBS.Stringifier`, `Src/OpenCBS.Shared`
**Target:** `new/backend/.../enums`, `.../text`, `.../shared`
**Acceptance criteria:**
- [ ] Given each enum, when its numeric or string value is read, then the value equals the old one (same codes stored in the DB).
- [ ] Given amounts and dates, when the Stringifier formats them, then the output matches the old text for the same inputs (decimal, date and culture cases).
- [ ] Given a CSV file from the old system, when it is read, then the same rows and fields come out.
- [ ] The source's tests are ported, or characterization tests are added for Stringifier (it has none).
**Data model:** none
**Notes:** `Shared` uses Windows-only code (6 files): drop it or replace it. log4net becomes SLF4J. Depends on M1.
**Estimate:** M

### M4: Messages and exception hierarchy
**Goal:** Move the translated texts and the business exception types with their error codes, and set up the error response format.
**Source:** `Src/OpenCBS.MultiLanguage` (resx), `Src/OpenCBS.ExceptionsHandler`
**Target:** `new/backend/.../i18n`, `.../exceptions`, `src/main/resources/messages`
**Acceptance criteria:**
- [ ] Given each error code of the old exception enums, when a business rule fails, then the new exception has the same code and the same translated message.
- [ ] Given a validation error, when the API handles it, then it returns HTTP 400 with the field errors in RFC 7807 format.
- [ ] Given every message key in the .resx files, when the message bundles load, then each key exists in every language.
**Data model:** none
**Notes:** Depends on M3. Mapping of error codes to HTTP status is written into the story notes.
**Estimate:** M

### M5: Domain: clients, locations, economic activities, custom fields
**Goal:** Move the client domain model: persons, groups, villages, corporates, members, contacts, banks, branches, locations and custom fields.
**Source:** `Src/OpenCBS.CoreDomain/Clients/*`, `Locations/*`, `EconomicActivities/*`, `CustomFields/*`, `Branch.cs`, `CustomizableField.cs`, `MFI.cs`
**Target:** `new/backend/.../domain/clients`, `.../domain/locations`
**Acceptance criteria:**
- [ ] Given a person, a group or a village, when its name, status and membership rules are applied, then the result matches the old code (ported tests).
- [ ] Given a district and province hierarchy, when a city is validated against it, then the same accept and reject results occur.
- [ ] Given a custom field of each type, when its value is validated, then the same error is raised.
- [ ] The source's client tests in `OpenCBS.Test.CoreDomain` are ported and pass.
**Data model:** clients, persons, groups, villages, members, contacts, banks, branches, provinces, districts, cities, economic activities, custom fields.
**Notes:** Pure domain classes, no database access in this story. Depends on M4.
**Estimate:** L

### M6: Domain: products, accounting model, currencies, users, teller and misc
**Goal:** Move product definitions, the accounting model (accounts, rules, bookings, currencies, exchange rates, fiscal years, provisioning, loan scale tables), users, roles, teller, funding lines and the remaining small domain classes.
**Source:** `Src/OpenCBS.CoreDomain/Products/*`, `Accounting/*` (except datasets), `Currency`, `ExchangeRate`, `User.cs`, `Role.cs`, `Teller.cs`, `Project.cs`, `FundingLines/*`, `Dashboard/*`, `Alerts/*`, `LoanCycles/*`, `CreditScoring/*`, `Document.cs`, `ReportAvailableForDownload.cs`
**Target:** `new/backend/.../domain/products`, `.../domain/accounting`, `.../domain/users`, `.../domain/funding`
**Acceptance criteria:**
- [ ] Given a loan or saving product with fees and rates, when product values are validated, then the same result as the old code (ported tests).
- [ ] Given an accounting rule and a booking, when the debit and credit legs are built, then the amounts and accounts match the old code.
- [ ] Given a user with roles, when rights are checked, then the same rights are granted or denied as before.
- [ ] The source's accounting and product tests are ported and pass.
**Data model:** products, accounts, accounting rules, bookings, currencies, exchange rates, fiscal years, users, roles, tellers, funding lines.
**Notes:** `DataSetElementaryMvts` (typed .NET DataSet) is replaced by a plain record, not ported. Depends on M5.
**Estimate:** L

### M7: Domain: loan model, events, tranches, rescheduling, guarantees
**Goal:** Move the loan contract model: the Loan aggregate, installments, tranches, guarantees, loan shares, collaterals, rescheduling and the loan event classes.
**Source:** `Src/OpenCBS.CoreDomain/Contracts/Loans/Loan.cs` (2,988 lines), `Installments/*`, `Tranches/*`, `Rescheduling/*`, `Guarantees/*`, `Collaterals/*`, `LoanShare.cs`, `LoanEntryFee.cs`, `Events/Loan/*`, `Events/Saving/*` (event classes only)
**Target:** `new/backend/.../domain/loans`, `.../domain/events`
**Acceptance criteria:**
- [ ] Given a loan with tranches and a reschedule, when the loan state is computed, then the state, dates and balances match the old code (ported tests).
- [ ] Given each loan event type, when it is applied to a contract, then the resulting balances match the old code.
- [ ] Given a guarantee and a loan share, when they are validated, then the same accept and reject results occur.
- [ ] The source's loan tests in `OpenCBS.Test.CoreDomain` are ported and pass.
**Data model:** loans, installments, tranches, guarantees, collaterals, loan events (no schema change).
**Notes:** Biggest single class in the repo (`Loan.cs`); the story may need to split if it takes more than one session. Depends on M6.
**Estimate:** L

### M8: Domain: loan installment calculations
**Goal:** Move the installment schedule calculation for declining, flat and exotic loans, including fixed principal and real-interest variants.
**Source:** `Src/OpenCBS.CoreDomain/Contracts/Loans/CalculateInstallments/*`, `Installments/ExoticInstallment.cs`, `Installments/Installment.cs`
**Target:** `new/backend/.../domain/loans/schedule`
**Acceptance criteria:**
- [ ] Given a declining loan with fixed installments, when the schedule is calculated, then each installment amount, interest and principal equals the old result to the cent.
- [ ] Given a flat loan and an exotic schedule, when the schedule is calculated, then the totals and last installment match the old code.
- [ ] Given rounding edge cases (half cents, zero interest, leap years), when the schedule is calculated, then the results match the old code.
- [ ] The ported and characterization tests for every strategy pass.
**Data model:** none (calculation only)
**Notes:** Decimal-critical: `BigDecimal` with the source's exact rounding and scale (mapping section 6). Depends on M7.
**Estimate:** L

### M9: Domain: loan repayment and fees
**Goal:** Move repayment logic: repaying next installments, late installments and late fees, interest and fee repayment, maximum repayable amount, and anticipated repayment fees.
**Source:** `Src/OpenCBS.CoreDomain/Contracts/Loans/LoanRepayment/*` (incl. `CalculateInstallments.cs` 1,069 lines, `CalculateRealInterestInstallments.cs` 631 lines, `CalculationBaseForLateFees.cs`)
**Target:** `new/backend/.../domain/loans/repayment`
**Acceptance criteria:**
- [ ] Given a partial, full and overpayment, when the repayment is applied, then the installments, fees and interest repaid equal the old code.
- [ ] Given a late installment, when late fees are calculated, then the fee amount and date match the old code.
- [ ] Given an anticipated full repayment, when fees are calculated, then the fee equals the old code for each calculation base.
- [ ] The ported repayment tests in `OpenCBS.Test.CoreDomain` pass.
**Data model:** none (calculation only)
**Notes:** Decimal and date critical (month-end, late day counts). Depends on M8.
**Estimate:** L

### M10: Domain: savings contracts, interest and export/import files
**Goal:** Move the savings domain (saving book and savings contracts, interest calculation and posting) and the customizable export/import file model.
**Source:** `Src/OpenCBS.CoreDomain/Contracts/Savings/*`, `Contracts/StockAccountBalance/*`, `Events/Saving/*`, `Export/*`
**Target:** `new/backend/.../domain/savings`, `.../domain/export`
**Acceptance criteria:**
- [ ] Given a savings account with daily, monthly or weekly interest, when interest is accrued and posted, then the amounts and posting dates match the old code.
- [ ] Given a withdrawal over the available balance, when it is validated, then it is rejected with the same error.
- [ ] Given a customizable export file configuration, when the file is built, then the columns and values match the old output.
- [ ] The ported savings and export tests pass.
**Data model:** none (domain only)
**Notes:** Depends on M7 and M6 (products).
**Estimate:** L

### M11: Persistence base: connections, SQL layer and database maintenance
**Goal:** Replace the connection manager, the remoting-based connection context and the raw SQL command helpers with Spring JDBC configuration. Move database maintenance (backup, compare, settings).
**Source:** `Src/OpenCBS.ConnectionManager/*`, `Src/OpenCBS.Manager/OpenCbsCommand.cs`, `DatabaseHelper.cs`, `QueryForObject/*`, `Database/*`
**Target:** `new/backend/.../persistence/base`, `.../config`
**Acceptance criteria:**
- [ ] Given a valid configuration, when the application starts, then it connects to SQL Server with the same database name as before.
- [ ] Given a query that returns NULL and a query that returns a decimal, when the mapping runs, then NULL becomes `null` and the decimal keeps its scale.
- [ ] Given a failed connection, when it is attempted, then the error is logged and returned as a clear problem response.
- [ ] Backup and compare behave as in the old code (characterization tests).
**Data model:** none (infrastructure)
**Notes:** The remoting-based and multi-connection code is replaced (see assumptions in mapping.md). Windows-only backup code is checked in the story. Depends on M2.
**Estimate:** M

### M12: Persistence: clients, branches, locations, economic activities, custom fields
**Goal:** Port the data access for clients and the related reference data.
**Source:** `Src/OpenCBS.Manager/Clients/ClientManager.cs` (3,569 lines), `BranchManager.cs`, `LocationsManager.cs`, `EconomicActivityManager.cs`, `CustomizableFieldsManager.cs`
**Target:** `new/backend/.../persistence/clients`, `.../persistence/locations`
**Acceptance criteria:**
- [ ] Given a client with each type (person, corporate, group, village), when it is saved and loaded, then all fields are equal to the old code's result.
- [ ] Given the client search with each criterion, when it runs, then the same clients are returned in the same order (`ORDER BY` in SQL).
- [ ] Given a branch and a location hierarchy, when they are read, then they match the old data.
- [ ] The ported `OpenCBS.Test.Manager` client tests pass against the test database.
**Data model:** clients, persons, groups, villages, members, contacts, branches, locations, economic activities, custom field values.
**Notes:** `ClientManager` is very large; if it doesn't fit one session, split it by client type. Depends on M5 and M11.
**Estimate:** L

### M13: Persistence: products, installment types, payment methods, collaterals
**Goal:** Port the data access for product definitions and their reference data.
**Source:** `Src/OpenCBS.Manager/Products/LoanProductManager.cs`, `SavingProductManager.cs`, `CollateralProductManager.cs`, `InstallmentTypeManager.cs`, `InstallmentTypeManagement.cs`, `PaymentMethodManager.cs`
**Target:** `new/backend/.../persistence/products`
**Acceptance criteria:**
- [ ] Given each loan and saving product, when it is saved and reloaded, then all fields and fee rules match the old code.
- [ ] Given a product with a client type restriction, when the products are listed for a client, then the same products appear.
- [ ] Given payment methods and installment types, when they are listed, then they match the old data and order.
- [ ] The ported `OpenCBS.Test.Manager` product tests pass.
**Data model:** loan products, saving products, collateral products, installment types, payment methods, product-client type links.
**Notes:** Depends on M6 and M11.
**Estimate:** M

### M14: Persistence: loan contracts, installments, projects, funding lines
**Goal:** Port the data access for loan contracts, their installments and the related projects and funding lines.
**Source:** `Src/OpenCBS.Manager/Contracts/LoanManager.cs` (2,413 lines), `InstallmentManager.cs`, `ProjectManager.cs`, `FundingLineManager.cs`
**Target:** `new/backend/.../persistence/loans`
**Acceptance criteria:**
- [ ] Given a loan with tranches and installments, when it is saved and reloaded, then installments, dates and amounts match the old code.
- [ ] Given a loan search, when it runs with each criterion, then the same loans are returned in the same order.
- [ ] Given a funding line with a repayment, when the balance is read, then it matches the old balance.
- [ ] The ported `OpenCBS.Test.Manager` loan tests pass.
**Data model:** loans, installments, tranches, projects, funding lines, loan-funding line links.
**Notes:** Large; split into "loan contract" and "installments and funding lines" if needed. Depends on M7 and M12.
**Estimate:** L

### M15: Persistence: savings contracts and savings events
**Goal:** Port the data access for savings accounts, their operations and interest.
**Source:** `Src/OpenCBS.Manager/Contracts/SavingManager.cs`, `Events/SavingEventManager.cs`
**Target:** `new/backend/.../persistence/savings`
**Acceptance criteria:**
- [ ] Given a savings account with operations, when it is reloaded, then the balance and the event history equal the old code.
- [ ] Given interest postings, when they are read, then the amounts and dates match the old code.
- [ ] Given a closed savings account, when its history is read, then the closure event is present as before.
- [ ] The ported savings tests in `OpenCBS.Test.Manager` pass.
**Data model:** savings accounts, savings events, interest postings.
**Notes:** Depends on M10 and M12.
**Estimate:** M

### M16: Persistence: loan, funding line and tranche events
**Goal:** Port the data access for the event history of loans, funding lines and tranches.
**Source:** `Src/OpenCBS.Manager/Events/EventManager.cs` (1,706 lines), `FundingLineEventManager.cs`, `TrancheEventManager.cs`
**Target:** `new/backend/.../persistence/events`
**Acceptance criteria:**
- [ ] Given a loan with events, when its event history is read, then the events, order and amounts equal the old code.
- [ ] Given an event cancellation, when it is run, then the same events are cancelled and balances restored.
- [ ] Given funding line events, when they are read, then they match the old data.
- [ ] The ported event tests in `OpenCBS.Test.Manager` pass.
**Data model:** loan events, funding line events, tranche events.
**Notes:** Depends on M7 and M14.
**Estimate:** M

### M17: Persistence: accounting
**Goal:** Port the data access for the chart of accounts, accounting rules, bookings, transactions, provisioning, loan scale tables, currencies and exchange rates.
**Source:** `Src/OpenCBS.Manager/Accounting/*` (AccountingTransactionManager 1,314 lines, AccountManager 718, AccountingRuleManager 585), `Currencies/*`, `Export/ExportManager.cs`
**Target:** `new/backend/.../persistence/accounting`
**Acceptance criteria:**
- [ ] Given a chart of accounts, when it is read, then accounts, categories and hierarchy match the old code.
- [ ] Given a booking, when it is posted and read, then debit, credit and the closing balances match the old code.
- [ ] Given a trial balance for a period, when it runs, then the totals equal the old output.
- [ ] The ported `OpenCBS.Test.Manager` accounting tests pass.
**Data model:** accounts, accounting rules, bookings, accounting transactions, currencies, exchange rates, fiscal years, provisioning, loan scale tables.
**Notes:** Money-critical. Depends on M6 and M11.
**Estimate:** L

### M18: Persistence: users, roles, teller, settings and support data
**Goal:** Port the data access for users, roles, tellers, application settings, branch holidays, pictures, questionnaires, menu items and the SQL tool.
**Source:** `Src/OpenCBS.Manager/UserManager.cs`, `RoleManager.cs`, `TellerManager.cs`, `Database/ApplicationSettingsManager.cs`, `NonWorkingDateManagement.cs`, `PicturesManager.cs`, `QuestionnaireManager.cs`, `MenuItemManager.cs`, `MFIManager.cs`, `SQLToolManager.cs`
**Target:** `new/backend/.../persistence/admin`
**Acceptance criteria:**
- [ ] Given a user with roles, when it is loaded, then the roles and rights equal the old code.
- [ ] Given the application settings, when they are read and changed, then the same values result as in the old code.
- [ ] Given a teller opening and closing, when it is read, then the balances match the old code.
- [ ] The ported `OpenCBS.Test.Manager` admin tests pass.
**Data model:** users, roles, rights, tellers, settings, non-working dates, pictures, questionnaires, menu items.
**Notes:** The SQL tool is an admin feature: confirm with the user whether it stays (suggested: keep it read-only). Depends on M6 and M11.
**Estimate:** M

### M19: Authentication, users and rights
**Goal:** Replace the desktop login and per-user remoting context with JWT authentication; enforce rights from the old roles on every API call.
**Source:** `Src/OpenCBS.GUI/Login/FrmLogin.cs`, `Src/OpenCBS.Services/SecurityAspect.cs`, `Src/OpenCBS.ConnectionManager/UserRemotingContext.cs`, `Src/OpenCBS.CoreDomain/User.cs` (rights)
**Target:** `new/backend/.../security`, `.../api/auth`
**Acceptance criteria:**
- [ ] Given a valid username and password, when the login endpoint is called, then a JWT is returned and the user's rights are included.
- [ ] Given an existing user with a password from the old system, when they log in, then login succeeds (or the story documents the reset path agreed with the user).
- [ ] Given a user without a right, when a protected endpoint is called, then the response is HTTP 403 in the problem details format.
- [ ] Given an expired or invalid token, when a protected endpoint is called, then the response is HTTP 401.
**Data model:** users, roles, rights (no schema change unless agreed).
**Notes:** The old password hash algorithm must be checked first (mapping assumption). Depends on M18.
**Estimate:** M

### M20: Reports engine and export
**Goal:** Set up JasperReports, the report data model and the export to PDF, Excel and zip. This is the base for every report story.
**Source:** `Src/OpenCBS.Reports/*` (12 files), the report base classes (`Reports/Forms`)
**Target:** `new/backend/.../reports`, `src/main/resources/reports`
**Acceptance criteria:**
- [ ] Given a sample report with fixed data, when it is exported to PDF, then the text and totals equal the old Crystal Reports output.
- [ ] Given a report with an export to Excel, when it is generated, then the rows and values equal the old export.
- [ ] Given report parameters (dates, branch), when the report is generated, then the parameters are applied as in the old code.
- [ ] Characterization tests for the old report output are added before the first report is converted.
**Data model:** none
**Notes:** Crystal Reports `.rpt` templates are rebuilt per report in M27 and M28. Depends on M7 and M11.
**Estimate:** M

### M21: Services infrastructure
**Goal:** Move the service base: service provider, transaction boundaries, validation and rule checks, the security checks, and the common error mapping.
**Source:** `Src/OpenCBS.Services/Services.cs`, `ServicesHelper.cs`, `DbAccess/*`, `Rules/*`, `SecurityAspect.cs`, `RoleServices.cs` (error types)
**Target:** `new/backend/.../services/base`, `.../services/rules`
**Acceptance criteria:**
- [ ] Given a service method that fails in the middle, when it runs, then the transaction rolls back as the old code did.
- [ ] Given a rule (e.g. regular expression check), when it is applied, then the same accept and reject results occur.
- [ ] Given a user without a right calling a service, when the check runs, then the same error is raised.
- [ ] The ported `OpenCBS.Test.Services` tests for these classes pass.
**Data model:** none
**Notes:** The remoting-based `DbAccess` code is replaced by plain service beans. Depends on M4 and M19.
**Estimate:** M

### M22: Services: clients (with API)
**Goal:** Move the client services and expose them as REST endpoints (`/api/v1/clients`, `/api/v1/locations`).
**Source:** `Src/OpenCBS.Services/ClientServices.cs` (1,291 lines), `LocationServices.cs`, `EconomicActivityServices.cs`, `BranchService.cs`, `CustomizableFieldsServices.cs`
**Target:** `new/backend/.../services/clients`, `.../api/clients`
**Acceptance criteria:**
- [ ] Given a client create request, when it is sent to `POST /api/v1/clients`, then the response matches the old validation and the created data.
- [ ] Given a client with a duplicate ID, when it is created, then HTTP 409 with the same error code as before.
- [ ] Given a client search, when it runs, then the result set and order match the old code.
- [ ] The ported `OpenCBS.Test.Services` client tests pass; an API test with a recorded request/response example is added.
**Data model:** clients and related reference data (no schema change).
**Notes:** Depends on M12 and M21.
**Estimate:** L

### M23: Services: loans (with API)
**Goal:** Move the loan services (opening, disbursement, repayment, rescheduling, closing) and expose them as REST endpoints.
**Source:** `Src/OpenCBS.Services/LoanServices.cs` (2,324 lines), `Rules/ValidateAmountofEventFundingLine.cs`, `EventProcessorServices.cs`
**Target:** `new/backend/.../services/loans`, `.../api/loans`
**Acceptance criteria:**
- [ ] Given a loan opened and disbursed, when the schedule is requested, then it equals the old code's schedule.
- [ ] Given a repayment with a fee, when it is posted, then the balances equal the old code.
- [ ] Given a loan closed, when the close is requested for a loan with an outstanding balance, then the same rejection occurs.
- [ ] The ported `OpenCBS.Test.Services` loan tests pass; API examples are recorded for open, repay and close.
**Data model:** loans, installments, events (no schema change).
**Notes:** Large; split into "open and disburse" and "repay and close" if needed. Depends on M9, M14, M16 and M21.
**Estimate:** L

### M24: Services: savings and products (with API)
**Goal:** Move savings services and product services and expose them as REST endpoints (`/api/v1/savings`, `/api/v1/products`).
**Source:** `Src/OpenCBS.Services/SavingServices.cs` (1,428 lines), `SavingProductServices.cs`, `ProductServices.cs` (861 lines), `CollateralProductServices.cs`, `PaymentMethodServices.cs`
**Target:** `new/backend/.../services/savings`, `.../services/products`, `.../api/savings`, `.../api/products`
**Acceptance criteria:**
- [ ] Given a savings deposit and a withdrawal, when posted, then the balance equals the old code.
- [ ] Given a product create with invalid fees, when it is sent, then the same validation error is returned.
- [ ] Given savings interest posting, when it runs, then the posted amounts equal the old code.
- [ ] The ported `OpenCBS.Test.Services` savings and product tests pass; API examples recorded.
**Data model:** savings, products (no schema change).
**Notes:** Depends on M10, M13, M15 and M21.
**Estimate:** L

### M25: Services: accounting, currencies, funding lines, event processing (with API)
**Goal:** Move accounting services, currencies, exchange rates, funding lines and the accounting closure, and expose them as REST endpoints.
**Source:** `Src/OpenCBS.Services/Accounting/*`, `Currencies/*`, `FundingLineServices.cs`, `StandardBookingServices.cs`, `ChartOfAccountsServices.cs` (483 lines), `ExportServices.cs`
**Target:** `new/backend/.../services/accounting`, `.../api/accounting`
**Acceptance criteria:**
- [ ] Given a period closure, when it runs, then the booked amounts and the trial balance equal the old code.
- [ ] Given an exchange rate, when a transaction in another currency is booked, then the converted amount equals the old code.
- [ ] Given a funding line with insufficient funds, when a disbursement is attempted, then the same rejection occurs.
- [ ] The ported `OpenCBS.Test.Services` accounting tests pass; API examples recorded.
**Data model:** accounts, bookings, currencies, exchange rates, funding lines (no schema change).
**Notes:** Money-critical. Depends on M17 and M21.
**Estimate:** M

### M26: Services: administration (with API)
**Goal:** Move the administration services (users, roles, branches, tellers, settings import/export, database services, credit scoring, questionnaires, MFI, projects, pictures, graphs) and expose them as REST endpoints.
**Source:** `Src/OpenCBS.Services/UserServices.cs`, `RoleServices.cs`, `TellerService.cs`, `ApplicationSettingsServices.cs`, `SettingsImportExportServices.cs`, `DatabaseServices.cs` (657 lines), `CreditScoringService.cs`, `QuestionnaireServices.cs`, `MFIServices.cs`, `ProjectServices.cs`, `PicturesServices.cs`, `GraphServices.cs`, `MenuItemServices.cs`, `SQLToolServices.cs`
**Target:** `new/backend/.../services/admin`, `.../api/admin`
**Acceptance criteria:**
- [ ] Given a role with rights, when it is changed, then the rights of its users change as in the old code.
- [ ] Given a settings export and import, when the file is imported, then the same settings result.
- [ ] Given a teller open and close, when it runs, then the balances match the old code.
- [ ] The ported `OpenCBS.Test.Services` admin tests pass; API examples recorded.
**Data model:** users, roles, branches, tellers, settings (no schema change).
**Notes:** Depends on M18, M19 and M21.
**Estimate:** L

### M27: Reports: client and loan reports
**Goal:** Rebuild the client and loan Crystal Reports as JasperReports templates, with the same data and layout, and expose them under `/api/v1/reports`.
**Source:** the Crystal Reports templates for clients and loans (inventory the `.rpt` files in the first step of the story), `Src/OpenCBS.Services/ServicesHelper.cs` (report data)
**Target:** `new/backend/.../reports/loans`, `.../reports/clients`, `src/main/resources/reports`
**Acceptance criteria:**
- [ ] Given a loan with installments, when the loan statement is generated, then the PDF text and totals equal the old report.
- [ ] Given the client list with a filter, when it is generated, then the rows equal the old report.
- [ ] Given the report parameters, when the request is sent, then the same parameters are used as in the old report.
- [ ] Each report has a characterization test that compares the new output with recorded values from the old one.
**Data model:** none
**Notes:** The number of reports is confirmed in the story. Depends on M20, M22 and M23.
**Estimate:** L

### M28: Reports: accounting, savings and teller reports
**Goal:** Rebuild the accounting, savings and teller Crystal Reports as JasperReports templates and expose them under `/api/v1/reports`.
**Source:** the Crystal Reports templates for accounting, savings and tellers (inventory the `.rpt` files in the first step of the story)
**Target:** `new/backend/.../reports/accounting`, `.../reports/savings`, `.../reports/teller`
**Acceptance criteria:**
- [ ] Given a trial balance for a period, when the report is generated, then the totals equal the old report.
- [ ] Given a savings statement, when it is generated, then the balances and dates equal the old report.
- [ ] Given a teller report for a day, when it is generated, then the amounts equal the old report.
- [ ] Each report has a characterization test with recorded values from the old output.
**Data model:** none
**Notes:** Depends on M20, M24 and M25.
**Estimate:** L

### M29: React app shell
**Goal:** Build the app shell (navigation, top bar, page header), the login screen and the shared components (data table, form fields, toast, empty and error states), and record the design in `docs/ui-guidelines.md`.
**Source:** the navigation and layout of `Src/OpenCBS.GUI/AppMain.cs`, `LotrasmicMainWindowForm.cs`, `FrmLogin.cs`, `DashboardForm.cs` (layout only)
**Target:** `new/frontend/src/app`, `new/frontend/src/components`, `docs/ui-guidelines.md`
**Acceptance criteria:**
- [ ] Given a valid login, when the user signs in, then the shell shows the menu items allowed by the user's rights.
- [ ] Given a user without a right, when a menu item is shown, then it is hidden and its route is blocked.
- [ ] Given the shared data table, when it is used, then it sorts, filters and paginates like the old list views.
- [ ] Given a screen with no data, when it loads, then an empty state and skeletons are shown.
**Data model:** none
**Notes:** UI design decisions (theme, colours, density) are asked in this story before the first screen. Depends on M19 and M1.
**Estimate:** M

### M30: UI: clients
**Goal:** Build the client screens (search, person, corporate, group, village and members) on the React shell.
**Source:** `Src/OpenCBS.GUI/Clients/*` (ClientForm 6,965 lines, NonSolidaryGroupForm, LoanSharesForm, MembersOfGroup, ProjectFollowUp), `Search/SearchClientForm.cs`, `UserControl/PersonUserControl.cs`, `GroupUserControl.cs`, `CorporateUserControl.cs`, `AddressUserControl.cs`
**Target:** `new/frontend/src/features/clients`
**Acceptance criteria:**
- [ ] Given a person form with an invalid birth date, when it is saved, then the same validation message appears inline.
- [ ] Given a group with members, when it is shown, then the members list equals the old screen.
- [ ] Given the client search, when it is run, then the results equal the API result (checked by a Playwright test).
- [ ] Given a delete or deactivate action, when it is confirmed, then the change is saved and a toast is shown.
**Data model:** none (uses the M22 API)
**Notes:** `ClientForm` is very large; split by client type if needed. Depends on M22 and M29.
**Estimate:** L

### M31: UI: loan contracts
**Goal:** Build the loan screens: open loan, disbursement, schedule, tranches, collateral, guarantors, rescheduling, contract search.
**Source:** `Src/OpenCBS.GUI/Contracts/*` (loan forms: `LoanDisbursementForm`, `AddTrancheForm`, `ContractCollateralForm`, `AddGuarantorForm`, `ContractReschedulingForm`, `EditContractSchedule`, `VillageAddLoanForm`, `VillageDisburseLoanForm`, `VillageCreditCommitteeForm`), `Search/SearchCreditContractForm.cs`
**Target:** `new/frontend/src/features/loans`
**Acceptance criteria:**
- [ ] Given a loan to be disbursed, when the disbursement form is confirmed, then the schedule shown equals the API schedule.
- [ ] Given a rescheduling request, when it is saved, then the new schedule matches the old one.
- [ ] Given an amount over the funding line, when it is entered, then the same validation error is shown.
- [ ] Given the contract search, when it is run, then the results match the API.
**Data model:** none (uses the M23 API)
**Notes:** Depends on M23 and M29.
**Estimate:** L

### M32: UI: loan repayment and cash operations
**Goal:** Build the repayment screens: repayment, fast repayment, maximum repayment, cash prevision and event cancellation.
**Source:** `Src/OpenCBS.GUI/Contracts/CreditContractRepayForm.cs` (1,010 lines), `FastRepaymentForm.cs`, `CashPrevisionForm.cs`, `EventCancelConfirmationForm.cs`, `FrmDeleteEventComment.cs`
**Target:** `new/frontend/src/features/loans/repayment`
**Acceptance criteria:**
- [ ] Given a repayment amount, when it is entered, then the shown split between fees, interest and principal equals the API result.
- [ ] Given an event cancellation, when it is confirmed with a comment, then the event is cancelled and the balance updates.
- [ ] Given a repayment that would exceed the amount due, when it is submitted, then the same warning is shown.
- [ ] The Playwright test covers a full repayment.
**Data model:** none
**Notes:** Depends on M23 and M29.
**Estimate:** M

### M33: UI: savings
**Goal:** Build the savings screens: open savings, operations (deposit, withdrawal, transfer), close and search.
**Source:** `Src/OpenCBS.GUI/Contracts/OpenSavingsForm.cs`, `SavingsOperationForm.cs` (614 lines), `CloseSavingsForm.cs`, `FastDepositForm.cs`, `VillageAddSavingsForm.cs`, `UserControl/SavingsListUserControl.cs`
**Target:** `new/frontend/src/features/savings`
**Acceptance criteria:**
- [ ] Given a deposit and a withdrawal, when they are submitted, then the shown balance equals the API balance.
- [ ] Given a withdrawal over the balance, when it is submitted, then the same error is shown.
- [ ] Given a savings close, when it is confirmed, then the account shows as closed.
- [ ] The Playwright test covers open, deposit and close.
**Data model:** none
**Notes:** Depends on M24 and M29.
**Estimate:** M

### M34: UI: products and configuration
**Goal:** Build the screens for loan products, saving products, collateral products, installment types, payment methods and funding lines.
**Source:** `Src/OpenCBS.GUI/Products/*` (FrmAddLoanProduct 2,451 lines, FrmAddSavingBookProduct, FrmAddCollateralProduct, availability lists), `Configuration/FrmInstallmentType.cs`, `AddPaymentMethodForm.cs`, `FrmFundingLine.cs`, `FrmFundingLineEvent.cs`
**Target:** `new/frontend/src/features/products`, `.../funding`
**Acceptance criteria:**
- [ ] Given a loan product with fees, when it is saved, then the values read back equal the old product.
- [ ] Given an invalid rate range, when it is saved, then the same validation message appears.
- [ ] Given a product list for a client type, when it is shown, then only allowed products appear.
- [ ] Playwright covers create and edit of one loan product.
**Data model:** none
**Notes:** `FrmAddLoanProduct` is very large; split by product part if needed. Depends on M24 and M29.
**Estimate:** L

### M35: UI: accounting
**Goal:** Build the accounting screens: chart of accounts, manual entries, journals, trial balance, standard bookings, closure, fiscal years, accounting rules and exchange rates.
**Source:** `Src/OpenCBS.GUI/Accounting/*` (ChartOfAccountsForm, AccountingJournals, AccountTrialBalance, AddBooking, ManualEntries, AccountingClosureForm, FiscalYear, FrmAccountingRules, ExchangeRateForm, ExportBookingsForm)
**Target:** `new/frontend/src/features/accounting`
**Acceptance criteria:**
- [ ] Given a manual entry that is not balanced, when it is submitted, then the same error is shown.
- [ ] Given a trial balance for a period, when it is shown, then the totals equal the API result.
- [ ] Given a closure, when it is confirmed, then the closure status updates.
- [ ] Given the booking export, when it is downloaded, then the file matches the old export.
**Data model:** none
**Notes:** Depends on M25 and M29.
**Estimate:** L

### M36: UI: teller, dashboard and audit trail
**Goal:** Build the teller screens (open and close teller, cash operations), the dashboard and the audit trail.
**Source:** `Src/OpenCBS.GUI/TellerManagement/*`, `DashboardForm.cs`, `AuditTrail/AuditTrailForm.cs`
**Target:** `new/frontend/src/features/teller`, `.../dashboard`, `.../audit`
**Acceptance criteria:**
- [ ] Given a teller that is opened, when the cash operation is posted, then the cash balance shown equals the API balance.
- [ ] Given the dashboard, when it loads, then the figures equal the API figures.
- [ ] Given the audit trail, when a filter is applied, then the entries equal the old list.
- [ ] Playwright covers open and close of a teller.
**Data model:** none
**Notes:** Depends on M26 and M29.
**Estimate:** M

### M37: UI: administration and settings
**Goal:** Build the administration screens: users, roles and rights, branches, general settings, locations, custom fields, contract codes, activities, import/export of settings and customizable files, database maintenance.
**Source:** `Src/OpenCBS.GUI/Configuration/*` (UserForm, FrmRoles, BranchesForm, FrmGeneralSettings 1,505 lines, FrmLocations, CustomizableFieldsForm, FrmSettingsImportExport), `Export/*`, `Database/*`, `Tools/frmSQLTool.cs`
**Target:** `new/frontend/src/features/admin`, `.../export`
**Acceptance criteria:**
- [ ] Given a role with rights, when it is saved, then the rights in the menu change for its users.
- [ ] Given a general setting, when it is changed, then the new value is used by the API as before.
- [ ] Given a customizable export configuration, when it is run, then the file matches the old export.
- [ ] Playwright covers user create and role assignment.
**Data model:** none
**Notes:** Database maintenance and SQL tool are shown only with the matching right; confirm whether they stay (mapping decision). Depends on M26 and M29.
**Estimate:** L

### M38: UI: reports
**Goal:** Build the report browser: choose a report, enter parameters, view and download the output.
**Source:** `Src/OpenCBS.GUI/Report Browser/*` (ReportBrowserForm, ReportParamsForm, ReportViewerForm, RepaymentCollectionSheetForm)
**Target:** `new/frontend/src/features/reports`
**Acceptance criteria:**
- [ ] Given a report with parameters, when it is run, then the PDF opens in the browser and matches the API output.
- [ ] Given an invalid date range, when it is run, then the same validation error appears.
- [ ] Given Excel export, when it is clicked, then the file downloads.
- [ ] Playwright covers one report from browse to download.
**Data model:** none
**Notes:** Depends on M27, M28 and M29.
**Estimate:** M

### M39: End-to-end comparison of old and new
**Goal:** Prove that the new system behaves like the old one on the main flows and data, before the old code is removed.
**Source:** all converted areas; old system run against the same test data
**Target:** `new/frontend/tests`, `new/backend/src/test/java/org/opencbs/e2e`
**Acceptance criteria:**
- [ ] Given the same test data, when the main flows run in old and new systems (create client, open loan, disburse, repay, close, savings, accounting closure), then balances and reports match.
- [ ] Given every report, when old and new outputs are compared by values, then all totals match.
- [ ] Given a list of known differences, when it is reviewed with the user, then each difference is accepted or fixed.
**Data model:** none
**Notes:** Depends on M30 to M38.
**Estimate:** M

### M40: Switch-over and removal of the old code
**Goal:** Make the new system the only system: remove `Src/` and the old scripts, update the documentation and the build pipeline, and record the release notes.
**Source:** `Src/` (all), `Sql/` (kept as migration history only if the user agrees)
**Target:** repository root, `docs/`
**Acceptance criteria:**
- [ ] Given the new system, when the build and tests run from a clean checkout, then they pass without any reference to `Src/`.
- [ ] Given the old code, when it is removed, then the migration history is kept in `docs/migration/`.
- [ ] Given the release, when the app is started with the production profile, then the health check passes and the migrations apply.
**Data model:** none
**Notes:** Only after M39 is approved by the user. Depends on M39.
**Estimate:** S
