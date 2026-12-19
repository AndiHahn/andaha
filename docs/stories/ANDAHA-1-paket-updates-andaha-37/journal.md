# Journal — ANDAHA-1

## Ablauf — 2026-12-19T22:04:45.291Z

Einstufung: Vollständig – Die Updates betreffen mehrere Teile des Repositorys: das Angular-Frontend (MiniClient) und sechs .NET-Projekte (CrossCutting, BudgetPlan, Collaboration, Identity, Monolith, Shopping, Work samt Tests). Damit ist das Kriterium „höchstens ein Teil“ für compact verletzt.

## Brainstorming — 2026-12-19T22:04:45.291Z

Story ANDAHA-1 (37 Paket-Updates) wurde untersucht. Betroffen sind der MiniClient (Angular 22, package.json und Lockfile) und die .NET-10-csproj-Dateien von CrossCutting, BudgetPlan, Collaboration, Identity, Monolith, Shopping, Work und deren Testprojekten. Es gibt keine Major-Updates. zone.js 0.15→0.16 ist laut Peer-Range von @angular/core kompatibel. Flow full, weil Frontend und Backend betroffen sind. Es gibt keine offenen Fragen.

Learned:
- Kein Central Package Management: die Versionen stehen direkt in jedem .csproj.
- Die Services referenzieren Andaha.CrossCutting.Application als NuGet-Paket 1.4.0 aus dem privaten Feed, nicht als ProjectReference.
- Der MiniClient bootet zonebasiert (app.config.ts provideZoneChangeDetection, Polyfill zone.js in angular.json), auch Tests über src/test-providers.ts.
- Laut package-lock.json erlaubt @angular/core die zone.js-Range ~0.15.0 || ~0.16.0.
- package.json enthält einen overrides-Block für ngx-mat-timepicker, der die Angular-Pakete angleicht.
- Das fünfte Projekt mit Microsoft.Identity.Web (+1 im Ticket) ist Work, EF-SqlServer/Tools '+1' ist Work.

Ruled out:
- Umstellung auf zoneless: nicht nötig für zone.js 0.16.
- EF-Migrationen: Patch-Update ohne Modelländerung.

Risks:
- zone.js 0.16 ist 0.x-Minor und damit potenziell breaking. Context7 hat keinen Eintrag, die Release Notes müssen beim Umsetzen geprüft werden.
- Drittanbieter-Pakete (ngx-mat-timepicker ~21, @meddv/ngx-pinch-zoom…

## Tasks 1, 2: repaired after the merge (round 1) — 2026-12-19T22:04:45.291Z

Red after merging the wave: build failed after Tasks 1, 2 (exit code 1): Failing items:
/var/lib/smartflow/work/andaha-T1-CWh0UN/repos/0/src/Services/Identity/Andaha.Services.Identity/ProgramExtensions.cs(69,21): error CS0433: The type 'DefaultAzureCredential' exists in both 'Azure.Core, Version=1.64.0.0, Culture=neutral, Publ…

The Identity build error (CS0433) is fixed, and the solution now builds with 0 errors. The BudgetPlan, Collaboration, Work and Shopping test projects all pass. I did not run the frontend tests (`npm test`) or `npx playwright install chromium`. Task 2's worktree run had already passed all 1033 MiniClient tests.

**Cause:** Azure.Security.KeyVault.Certificates 4.10.0 pulls in Azure.Core 1.64. That version contains `DefaultAzureCredential` itself. The transitive Azure.Identity 1.17.1 (from Microsoft.Data.SqlClient) defines the same types, so `ProgramExtensions.cs` hit the ambiguity.

**Fix:** In `Andaha.Services.Identity.csproj` I added an MSBuild target. It gives the transitive Azure.Identity reference the extern alias `AzureIdentityLegacy`, so the code resolves the Azure.Core types. There is no code change, and Certificates stays at 4.10.0 as planned. The csproj has a comment saying to remove the target once Azure.Identity can be raised. I couldn't raise it here because the private NuGet feed returns 401 for packages that aren't cached.

I first tried reverting Certificates…

## Task 1: Backend-NuGet-Updates — 2026-12-19T22:04:45.291Z

Bumped NuGet versions in 11 .csproj files (CrossCutting.Application, BudgetPlan/Collaboration/Shopping/Work services and their Tests, Identity, Monolith) exactly as in the plan. The Andaha.CrossCutting.Application package ref stays 1.4.0. Grep for the old versions finds nothing. A reviewer confirmed spec compliance and that only Version attributes changed. Restore, build and tests of the service and test projects could NOT be run: they need the private feed, which returns 401 here. Only CrossCutting.Application restored and built (0 errors).

Learned:
- Restore of Andaha.sln fails with NU1301/401 on the private Azure DevOps feed because the sandbox has no credentials.
- Andaha.CrossCutting.Application 1.4.0 is not in the local cache, so the service and test projects cannot build here.
- Dapr 1.19.1 and EF Core 10.0.16 are in the local NuGet cache. Identity.Web 4.19.0, JwtBearer, KeyVault.Certificates 4.10.0, CodeGeneration.Design 10.0.3 and Blobs 12.30.2 are not cached, so their availability is unverified.
- No Migrations or model snapshots were touched.

Ruled out:
- Using --ignore-failed-sources for the solution restore: it ran into the 30-minute timeout without finishing.

Risks:
- The runner's solution build and tests are the first real check of NU1605/NU1608 conflicts, obsolete-API warnings and the Sqlite EF tests after the bumps.
- If the runner also has no feed credentials, the build will fail for reasons un…

## Task 2: Frontend-npm-Updates MiniClient inkl. zone.js 0.16 — 2026-12-19T22:04:45.291Z

MiniClient package.json updated to Angular ^22.3.4 (build/cli ^22.3.2), chart.js ^4.6.3, zone.js ~0.16.4, vitest and @vitest/browser-playwright ^5.1.2, playwright ^1.66.1. package-lock.json was regenerated. ng build is OK. ng test --watch=false: 131 files, 1033 tests, all green. No code changes were needed. The reviewer confirmed spec compliance and that the lockfile resolves to core 22.3.4, zone.js 0.16.4, playwright 1.66.1 and vitest 5.1.2.

Learned:
- zone.js 0.16.0 has one breaking change, dropping IE/non-Chromium Edge, which is irrelevant here. 0.16.1 to 0.16.4 are fixes with no API change. The zone.js polyfill in angular.json and provideZoneChangeDetection() in app.config.ts and test-providers.ts work unchanged.
- The first npm install failed with ERESOLVE because the old lockfile pinned vitest and @vitest/browser at 5.1.0, which conflicts with @vitest/browser-playwright 5.1.2. Deleting the lockfile and running npm install fixed it, with no overrides change.
- Playwright 1.66.1 needs chromium build 1260. The container only had 1243 in a read-only /opt/ms-playwright, so the implementer downloaded it to a /tmp path and ran the tests with a PLAYWRIGHT_BROWSERS_PATH prefix.
- dist/ and node_modules/ in the worktree are gitignored.

Ruled out:
- Moving to zoneless change detection: not needed for zone.js 0.16.
- Running `npm ci` before the build: it would wipe node_modules.

Risks:
- R…
