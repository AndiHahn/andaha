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

## Review fixes (blocked) — 2026-12-19T22:04:45.291Z

I changed nothing, because none of findings 1 to 3 can be fixed from here. Findings 1 and 3 need edits to protected paths. Finding 2 needs a package that cannot be restored in this environment. The working tree is clean; I restored the csproj after a trial edit.

Learned:
- Finding 2 trial: I added Azure.Identity 1.21.0 as a direct PackageReference in Andaha.Services.Identity.csproj and ran dotnet restore. It failed with NU1301/401 on the private feed (it tried to fetch Azure.Core 1.53.0 and Azure.Identity). The feed credentials are missing, and the local cache has only Azure.Identity 1.11.4, 1.17.1 and 1.17.2. I could not verify the vendor-recommended fix, and the build would break if the runner has no credentials either.
- Findings 1 and 3 are accurate: the Azure.Identity extern-alias workaround is documented only in journal.md, and docs/stories/ANDAHA-1-paket-updates-andaha-37/decisions.md and story.md are protected paths. The PR text is the runner's job, not mine.
- The Key Vault certificate startup smoke test (finding 1) is a staging or release action. It cannot be a code change.

Ruled out:
- Replacing the alias target blindly with Azure.Identity >= 1.21 without a restore. That would break the build with no evidence.
- Writing the decisions or story notes elsewhere to dodge the protected path.

Risks:
- The alias target in Andaha.Services.Identity.csproj stays in place. DefaultAzureCredential then binds to the Azure…

## Questions (implementing) — 2026-12-19T22:04:45.291Z

1. How should findings 1 to 3 be handled, given that decisions.md and story.md are protected paths and the private NuGet feed returns 401 here? Context: Findings 1 and 3 ask to record the Azure.Identity alias workaround and the credential-source change in decisions.md and story.md. Both are under docs/stories/, which this step may not change. Finding 2 asks to replace the alias target with a direct Azure.Identity >= 1.21 reference. I could not restore it here: the feed returned 401 for Azure.Core 1.53.0 and Azure.Identity. Proposal: Have the owners add the decisions.md and story.md entries by hand and open a follow-up ticket for the Azure.Identity >= 1.21 switch, covering Identity, Shopping and Monolith. Keep the alias workaround until then. Options: Owners write the docs and open a follow-up ticket for the Azure.Identity >= 1.21 switch; keep the alias workaround for now | Provide feed credentials in the runner so this step can try the Azure.Identity 1.21+ PackageReference; owners still write the docs | Allow this step to edit decisions.md and story.md under docs/stories/

## Answers (implementing) — 2026-12-20T12:58:05.296Z

No answers.

## Review fixes — 2026-12-20T12:58:05.296Z

I changed no files for findings 1 to 3. The previous run of this step asked the owners how to handle them, and the journal shows 'No answers', so I did not repeat the question. The findings are accurate, but none can be fixed in this step.

Learned:
- Findings 1 and 3 are accurate. They ask for the Azure.Identity alias workaround and the credential-source change to be recorded in decisions.md and story.md, both under docs/stories/, which this step may not change. The PR text is written by the runner, not by this step.
- The Key Vault certificate startup smoke test in finding 1 is a staging or release action, not a code change.
- Finding 2 is the right fix in principle: a direct Azure.Identity >= 1.21 PackageReference. In the earlier trial, restoring Azure.Identity 1.21.0 failed with NU1301/401 on the private feed, because the sandbox has no feed credentials. The local NuGet cache has only Azure.Identity 1.11.4, 1.17.1 and 1.17.2. I did not retry the restore in this run. The only evidence is that earlier trial.
- If the runner has feed credentials, the fix is to delete the AliasTransitiveAzureIdentity target in Andaha.Services.Identity.csproj and add the Azure.Identity >= 1.21 PackageReference there. Then build and run the Identity project.

Ruled out:
- Replacing the alias target with Azure.Identity >= 1.21 without being able to restore it. A build failure would be the likely result, and there is no evidence it works.
- Writing the…

## Review round 1 — 2026-12-21T13:18:11.569Z

I added src/CrossCutting/nuget.config. It clears the inherited sources and lists only nuget.org, so the CrossCutting project no longer depends on the private andaha-feed or its PAT placeholder from the root nuget.config. The csproj is unchanged.

Learned:
- All PackageReferences in Andaha.CrossCutting.Application come from nuget.org. dotnet restore of that project succeeded with only nuget.org in 6 s, without feed credentials.
- The services consume CrossCutting as the PackageReference Andaha.CrossCutting.Application 1.4.0 from andaha-feed, not as a ProjectReference. Their own nuget.config files still list andaha-feed, and the new file does not affect them.

Ruled out:
- Changing the root nuget.config: the reviewer asked for a file nearer the project that overrides the root config, not for a change to the root config.

Risks:
- Any future CrossCutting dependency that is published only on andaha-feed would fail to restore until it is added to src/CrossCutting/nuget.config.
