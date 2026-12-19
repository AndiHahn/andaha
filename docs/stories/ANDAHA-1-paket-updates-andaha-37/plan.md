# ANDAHA-1 Paket-Updates (37) – Implementierungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Alle 37 im Ticket gemeldeten Pakete auf die Zielversion heben, Code nur bei Bedarf anpassen, Build und Tests grün.

**Architecture:** Keine Architekturänderung. Zwei unabhängige Tasks in einer Welle: Backend (NuGet-Versionen direkt in den `.csproj`, kein Central Package Management) und Frontend (MiniClient `package.json` + neu erzeugtes `package-lock.json`, inkl. Prüfung zone.js 0.16).

**Tech Stack:** .NET 10, EF Core 10, Dapr, Microsoft.Identity.Web; Angular 22, Vitest 5 mit `@vitest/browser-playwright`, zone.js.

**Spec:** `docs/stories/ANDAHA-1-paket-updates-andaha-37/design.md` (Story: `docs/stories/ANDAHA-1-paket-updates-andaha-37/story.md`)

**Left to a person:**
- Update von `Andaha.CrossCutting.Application` (NuGet-Paket 1.4.0, privater Feed) in BudgetPlan, Collaboration, Shopping, Work – laut Ticket zurückgestellt, ebenso die Veröffentlichung einer neuen Version dieser Bibliothek.
- Eintrag einer eventuellen Zurückstellung (Error handling, AC2) in `docs/stories/…/story.md` – der Runner darf `docs/stories/` nicht ändern; Implementer melden zurückgestellte Pakete im Task-Ergebnis/PR-Text.

## Global Constraints

- Jedes Paket genau auf die Zielversion aus dem Ticket heben, keine anderen Pakete ändern (z. B. `Microsoft.NET.Test.Sdk`, `Microsoft.VisualStudio.Azure.Containers.Tools.Targets`, `Microsoft.Graph`, `Azure.AI.*` bleiben).
- npm: Range-Präfix (`^`/`~`) bleibt erhalten, nur die Mindestversion steigt. Lockfile per `npm install` im MiniClient-Ordner neu erzeugen. Peer-Konflikte nur über den bestehenden `overrides`-Block lösen, **nie** `--force` oder `--legacy-peer-deps`.
- App bleibt zonebasiert (`provideZoneChangeDetection()` in `app.config.ts` und `src/test-providers.ts`), keine Umstellung auf zoneless.
- Fallstrick Angular: seit v17 sind nur die Imports `zone.js` und `zone.js/testing` erlaubt – keine `zone.js/dist/...`-Pfade einführen.
- Keine EF-Migrationen, keine Modelländerung (EF Core 10.0.14 → 10.0.16 ist Patch).
- Lässt sich ein Update nicht mit vertretbarer Anpassung grün bekommen: Paket auf alter Version lassen und Grund im Task-Ergebnis nennen (AC2).
- Alle Befehle laufen im Repository; keine Pfade außerhalb (kein `/tmp`, `~`). Tool-Caches (NuGet, npm, Playwright-Browser) bleiben an ihrem Standardort außerhalb des Repos.

## Review Focus

- Monolith hat nur `Microsoft.Identity.Web` als Update; Work ist das „+1“ bei Microsoft.Identity.Web, EF SqlServer und EF Tools; Shopping und Work sind das „+2“ bei Microsoft.EntityFrameworkCore – keins davon darf vergessen werden (Grep-Prüfung in Task 1).
- `Microsoft.AspNetCore.Http.Abstractions` steht auf `2.3.13` → `2.3.15` (nicht 10.0.x) – nicht mit den 10.0.x-Paketen verwechseln.
- `Microsoft.VisualStudio.Web.CodeGeneration.Design` springt auf `10.0.3`, nicht `10.0.16`.
- zone.js 0.16: Release Notes auf Breaking Changes prüfen (z. B. entfernte Legacy-/Deep-Imports, geänderte Patches); Bootstrap und Testumgebung müssen weiter laufen.
- playwright 1.66.1 braucht passende Browser-Binaries für die Vitest-Browser-Tests; `playwright` und `@vitest/browser-playwright` müssen im Lockfile konsistent aufgelöst sein (genau eine `playwright`/`playwright-core`-Version).

## Acceptance criteria coverage

- AC1: Task 1, Task 2
- AC2: Task 1, Task 2
- AC3: Task 2

---

### Task 1: Backend-NuGet-Updates

**UI:** no
**Difficulty:** simple
**Hängt ab von:** –

**Files:**
- Modify: `src/CrossCutting/Andaha.CrossCutting.Application/Andaha.CrossCutting.Application.csproj`
- Modify: `src/Services/BudgetPlan/Andaha.Services.BudgetPlan/Andaha.Services.BudgetPlan.csproj`
- Modify: `src/Services/BudgetPlan/Andaha.Services.BudgetPlan.Tests/Andaha.Services.BudgetPlan.Tests.csproj`
- Modify: `src/Services/Collaboration/Andaha.Services.Collaboration/Andaha.Services.Collaboration.csproj`
- Modify: `src/Services/Collaboration/Andaha.Services.Collaboration.Tests/Andaha.Services.Collaboration.Tests.csproj`
- Modify: `src/Services/Identity/Andaha.Services.Identity/Andaha.Services.Identity.csproj`
- Modify: `src/Services/Monolith/Andaha.Services.Monolith/Andaha.Services.Monolith.csproj`
- Modify: `src/Services/Shopping/Andaha.Services.Shopping/Andaha.Services.Shopping.csproj`
- Modify: `src/Services/Shopping/Andaha.Services.Shopping.Tests/Andaha.Services.Shopping.Tests.csproj`
- Modify: `src/Services/Work/Andaha.Services.Work/Andaha.Services.Work.csproj`
- Modify: `src/Services/Work/Andaha.Services.Work.Tests/Andaha.Services.Work.Tests.csproj`
- Modify (nur falls Build/Tests es erzwingen): betroffene `.cs`-Dateien der obigen Projekte

**Interfaces:** keine – reine Versionsänderung.

- [ ] **Step 1: Versionen in `Andaha.CrossCutting.Application.csproj` ersetzen**
  - `Dapr.Client` 1.19.0 → `1.19.1`
  - `Microsoft.AspNetCore.Http.Abstractions` 2.3.13 → `2.3.15`
  - `Microsoft.EntityFrameworkCore` 10.0.14 → `10.0.16`
  - `Microsoft.Extensions.DependencyInjection.Abstractions` 10.0.14 → `10.0.16`
  - `Microsoft.Extensions.Logging.Abstractions` 10.0.14 → `10.0.16`

- [ ] **Step 2: Versionen in BudgetPlan, Collaboration, Shopping, Work (Service-Projekte) ersetzen**
  - In allen vier: `Dapr.AspNetCore` → `1.19.1`; `Microsoft.AspNetCore.Authentication.JwtBearer`, `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.Design`, `Microsoft.EntityFrameworkCore.SqlServer`, `Microsoft.EntityFrameworkCore.Tools` → `10.0.16`; `Microsoft.Identity.Web` → `4.19.0`
  - Zusätzlich BudgetPlan und Collaboration: `Dapr.Client` → `1.19.1`
  - Zusätzlich Shopping: `Azure.Storage.Blobs` 12.30.1 → `12.30.2`
  - `Andaha.CrossCutting.Application` bleibt unverändert (privater Feed, zurückgestellt).

- [ ] **Step 3: Versionen in Identity und Monolith ersetzen**
  - Identity: `Azure.Security.KeyVault.Certificates` 4.8.0 → `4.10.0`; `Microsoft.AspNetCore.Authentication.Facebook`, `Microsoft.AspNetCore.Authentication.Google`, `Microsoft.AspNetCore.Identity.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.SqlServer`, `Microsoft.EntityFrameworkCore.Tools` → `10.0.16`; `Microsoft.VisualStudio.Web.CodeGeneration.Design` 10.0.2 → `10.0.3`
  - Monolith: `Microsoft.Identity.Web` 4.18.0 → `4.19.0`

- [ ] **Step 4: Testprojekte heben**
  - In BudgetPlan.Tests, Collaboration.Tests, Shopping.Tests, Work.Tests: `Microsoft.EntityFrameworkCore.Sqlite` 10.0.14 → `10.0.16`

- [ ] **Step 5: Vollständigkeit per Suche prüfen**
  Run: Grep über `**/*.csproj` nach `Version="10.0.14"`, `Version="1.19.0"`, `Version="4.18.0"`, `Version="2.3.13"`, `Version="4.8.0"`, `Version="12.30.1"`, `Version="10.0.2"`
  Expected: keine Treffer.

- [ ] **Step 6: Restore, Build und Tests**
  Run: `dotnet restore Andaha.sln` dann `dotnet build Andaha.sln` dann `dotnet test Andaha.sln`
  Expected: Restore ohne NU1605/NU1608 (Downgrade/Version-Konflikt), Build ohne Fehler, alle bestehenden Tests der vier Services (EF Core Sqlite mit den vorhandenen Testdaten) grün. Die bestehenden Sqlite-Tests sind die inhaltliche Prüfung der EF-Abfragen nach dem Patch-Update. Neue Fehler oder als Fehler gewertete Obsolete-Warnungen minimal im Code beheben; ist das nicht vertretbar, betroffenes Paket auf alter Version lassen und im Ergebnis begründen.

- [ ] **Step 7: Sicherstellen, dass keine Migration nötig ist**
  Run: die bestehenden Tests, die Modell und Migrationen vergleichen (falls vorhanden), laufen in Step 6 mit; keine Dateien unter `Migrations/` ändern.
  Expected: keine Änderungen an Migrationen oder Model-Snapshots.

- [ ] **Step 8: Commit**
  ```bash
  git add src/CrossCutting src/Services
  git commit -m "chore(deps): update backend NuGet packages (ANDAHA-1)"
  ```

---

### Task 2: Frontend-npm-Updates MiniClient inkl. zone.js 0.16

**UI:** yes
**Difficulty:** medium
**Hängt ab von:** –

**Files:**
- Modify: `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/package.json`
- Modify: `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/package-lock.json` (generiert, nur dieser Task)
- Modify (nur falls zone.js 0.16 oder Angular 22.3 es erzwingen): `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/src/app/app.config.ts`, `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/src/test-providers.ts`, `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/angular.json`

**Interfaces:** keine – `provideZoneChangeDetection()` bleibt unverändert im Einsatz.

- [ ] **Step 1: zone.js-0.16-Release-Notes prüfen (AC3)**
  Context7 hat keinen Eintrag für zone.js; Release Notes/CHANGELOG von zone.js 0.16.x (angular/angular, `packages/zone.js/CHANGELOG.md`) lesen. Prüfen: entfernte/umbenannte Entry-Points, geänderte Patches, Testing-Setup. Abgleichen mit der Nutzung im Projekt: Polyfill `zone.js` in `angular.json`, `provideZoneChangeDetection()` in `app.config.ts` und `src/test-providers.ts`. Ergebnis (welche Breaking Changes relevant waren und was angepasst wurde, oder „keine Anpassung nötig“) im Task-Ergebnis festhalten.

- [ ] **Step 2: `package.json` anpassen (Präfix bleibt)**
  - dependencies: `@angular/animations`, `@angular/cdk`, `@angular/common`, `@angular/compiler`, `@angular/core`, `@angular/forms`, `@angular/material`, `@angular/material-moment-adapter`, `@angular/platform-browser`, `@angular/router`, `@angular/service-worker` → `^22.3.4`; `chart.js` → `^4.6.3`; `zone.js` → `~0.16.4`
  - devDependencies: `@angular/build`, `@angular/cli` → `^22.3.2`; `@angular/compiler-cli` → `^22.3.4`; `@vitest/browser-playwright` → `^5.1.2`; `playwright` → `^1.66.1`; `vitest` → `^5.1.2`
  - `overrides`-Block (`$@angular/...`-Referenzen für ngx-mat-timepicker) unverändert lassen; nur erweitern, falls `npm install` einen Peer-Konflikt meldet.

- [ ] **Step 3: Lockfile neu erzeugen**
  Run (im Ordner `src/WebApps/MiniClient/Andaha.WebApps.MiniClient`): `npm install`
  Expected: ohne ERESOLVE; `package-lock.json` löst `@angular/core` auf 22.3.4, `zone.js` auf 0.16.x (≥0.16.4), `playwright` auf 1.66.x (≥1.66.1), `vitest` auf 5.1.x (≥5.1.2) auf. Mit `npm ls zone.js @angular/core playwright vitest` prüfen: keine `invalid`/`ERR`-Einträge, Peer-Range von `@angular/core` (`~0.15.0 || ~0.16.0`) erfüllt.

- [ ] **Step 4: Playwright-Browser passend zur neuen Version installieren**
  Run: `npx playwright install chromium` (Cache am Standardort außerhalb des Repos)
  Expected: Installation erfolgreich.

- [ ] **Step 5: Build und Tests**
  Run: `npm ci` dann `npx ng build` dann `npx ng test --watch=false`
  Expected: Build ohne Fehler; alle bestehenden Vitest-Browser-Tests grün (sie laufen über `src/test-providers.ts` zonebasiert und prüfen damit die Zone-Integration inhaltlich). Bei Fehlern durch zone.js 0.16 oder Angular 22.3: minimal in `app.config.ts`/`test-providers.ts`/`angular.json` anpassen (nur `zone.js`/`zone.js/testing` als Imports); ist das nicht vertretbar, betroffenes Paket auf alter Version lassen und im Ergebnis begründen.

- [ ] **Step 6: Commit**
  ```bash
  git add src/WebApps/MiniClient/Andaha.WebApps.MiniClient
  git commit -m "chore(deps): update MiniClient npm packages incl. zone.js 0.16 (ANDAHA-1)"
  ```

Hinweis UI-Verifikation (abschließender Schritt des Runners): Smoke-Test – App startet, Startseite rendert, Navigation, Material-Komponenten (Datepicker mit Moment-Adapter) und Charts funktionieren.
