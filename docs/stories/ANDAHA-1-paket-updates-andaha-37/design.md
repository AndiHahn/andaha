## Goal
Alle 37 von SmartMaintenance gemeldeten Paket-Updates in `andaha` auf die Zielversion heben, den Code nur wo nötig anpassen und Build sowie Tests grün halten (AC1–AC3). Es gibt kein Major-Update. zone.js 0.15 → 0.16 ist das einzige Update mit Major-Charakter (0.x-SemVer), deshalb gilt dafür die Breaking-Change-Prüfung aus AC3.

## Context
- **Frontend:** `src/WebApps/MiniClient/Andaha.WebApps.MiniClient` (Angular 22, Vitest mit Browser-Playwright, `package.json` + `package-lock.json`). Die App bootet mit Zone.js (`app.config.ts` → `provideZoneChangeDetection()`, Polyfill `zone.js` in `angular.json`). Tests nutzen `src/test-providers.ts` mit `provideZoneChangeDetection()`. Ein `overrides`-Block hält die Angular-Pakete von `ngx-mat-timepicker` auf der App-Version.
- **Backend:** .NET 10 Services (BudgetPlan, Collaboration, Identity, Monolith, Shopping, Work) plus Testprojekte (Sqlite) und die Bibliothek `Andaha.CrossCutting.Application`. Die Versionen stehen direkt in jedem `.csproj`. Es gibt kein Central Package Management und kein `Directory.Packages.props`.
- Die Services beziehen `Andaha.CrossCutting.Application` als NuGet-Paket 1.4.0 aus dem privaten Feed. Das Ticket stellt dieses Update ausdrücklich zurück.

## Decisions
- Alle 37 Pakete werden genau auf die Zielversion aus dem Ticket gehoben. Es wird nichts zurückgestellt, solange Build und Tests grün sind.
- zone.js wird von `~0.15.1` auf `~0.16.4` gehoben. Laut aktuellem `package-lock.json` erlaubt die Peer-Dependency von `@angular/core` `~0.15.0 || ~0.16.0`. Die App bleibt zonebasiert, eine Umstellung auf zoneless gehört nicht zu diesem Ticket.
- Bei npm-Paketen bleibt das Range-Präfix (`^` bzw. `~`) erhalten, nur die Mindestversion wird angehoben. `package-lock.json` wird mit `npm install` neu erzeugt.
- NuGet-Versionen werden pro `.csproj` direkt ersetzt, auch in `Andaha.CrossCutting.Application.csproj`.
- `Andaha.CrossCutting.Application` (privater Feed) bleibt laut Ticket zurückgestellt.

## Architecture and components
Es gibt keine Architekturänderung. Betroffene Dateien:
- `src/WebApps/MiniClient/Andaha.WebApps.MiniClient/package.json` und `package-lock.json`
- `src/CrossCutting/Andaha.CrossCutting.Application/Andaha.CrossCutting.Application.csproj`
- `src/Services/{BudgetPlan,Collaboration,Shopping,Work}/Andaha.Services.*/Andaha.Services.*.csproj`
- `src/Services/Identity/Andaha.Services.Identity/Andaha.Services.Identity.csproj`
- `src/Services/Monolith/Andaha.Services.Monolith/Andaha.Services.Monolith.csproj`
- `src/Services/{BudgetPlan,Collaboration,Shopping,Work}/Andaha.Services.*.Tests/*.csproj` (EF Core Sqlite)

Quellcode wird nur angepasst, wenn Build oder Tests nach dem Update Fehler oder neue Obsolete-Warnungen zeigen, die als Fehler gelten.

Vorgeschlagene Tasks:
1. Backend-NuGet-Updates
2. Frontend-npm-Updates inklusive Lockfile und Prüfung von zone.js 0.16

## Data and API
Keine Änderung an Datenmodell, Migrationen oder öffentlichen APIs. EF Core 10.0.14 → 10.0.16 ist ein Patch. Es wird keine Migration erzeugt.

## Checked libraries
- **Angular (`/angular/angular`, 22.3):**
  - Verwendet: `provideZoneChangeDetection(options?)`. Die API bleibt unverändert.
  - Seit v21 laufen alle Apps über denselben Scheduler, Zone-Apps behalten das NgZone-basierte Scheduling.
  - Fallstrick: Seit v17 sind nur noch die Imports `zone.js` und `zone.js/testing` erlaubt. Das Projekt nutzt nur `zone.js` in `angular.json`, das passt.
- **zone.js 0.16:** Kein Context7-Eintrag. Die Kompatibilität wurde über die Peer-Range von `@angular/core` im Lockfile (`~0.15.0 || ~0.16.0`) belegt. Die Breaking Changes sind in den Release Notes von zone.js 0.16 nachzulesen und beim Umsetzen zu prüfen.
- **Übrige Pakete (Minor/Patch):** Microsoft.Identity.Web, Azure SDKs, Dapr, EF Core, ASP.NET Core, chart.js, vitest, playwright. Es werden keine neuen APIs verwendet, daher war keine Context7-Abfrage nötig.

## Required configuration
none

## UI
Keine sichtbare Änderung. Weil Frontend-Abhängigkeiten geändert werden, prüft die UI-Verifikation per Smoke-Test, dass die App startet, die Startseite rendert und die Navigation sowie Material-Komponenten (z. B. Datepicker mit Moment-Adapter, Charts) funktionieren.

## Error handling
- Schlägt ein einzelnes Update fehl (Build- oder Testfehler, der sich nicht mit vertretbarer Anpassung beheben lässt): Paket auf der alten Version lassen, Grund im PR bzw. in der Story dokumentieren (AC2) und die übrigen Updates fertigstellen.
- Konflikte bei npm-Peer-Dependencies (z. B. `ngx-mat-timepicker`, `@meddv/ngx-pinch-zoom`, `ng2-charts`) werden über den bestehenden `overrides`-Mechanismus gelöst, nicht mit `--force` oder `--legacy-peer-deps`.

## Testing
- Backend: `dotnet build` und `dotnet test` über `Andaha.sln` (Unit-Tests der vier Services mit EF Core Sqlite).
- Frontend: `npm ci`, `ng build`, `ng test --watch=false` (Vitest mit Playwright-Browser).
- Es werden keine neuen Tests geschrieben, die bestehende Suite ist das Regressionsnetz.

## Out of scope
- Update von `Andaha.CrossCutting.Application` aus dem privaten Feed sowie Veröffentlichung einer neuen Paketversion dieser Bibliothek.
- Umstellung auf zoneless Change Detection.
- Updates von Paketen, die nicht im Ticket stehen.