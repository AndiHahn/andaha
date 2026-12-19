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
