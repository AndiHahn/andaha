# Entscheidungen – ANDAHA-1

Stand: 2026-12-19, Versuch 1

1. **Alle 37 Pakete werden exakt auf die Zielversion aus dem Ticket gehoben, bei npm bleibt das Range-Präfix (^/~) erhalten.** – Das entspricht AC2 und dem bestehenden Stil der package.json.
2. **zone.js wird auf ~0.16.4 gehoben, die App bleibt zonebasiert.** – Die Peer-Range von @angular/core 22 erlaubt ~0.16.0, und eine Umstellung auf zoneless ginge über das Ticket hinaus.
3. **package-lock.json wird per npm install neu erzeugt, Peer-Konflikte werden über den bestehenden overrides-Block gelöst und nie mit --force oder --legacy-peer-deps.** – So bleibt der Abhängigkeitsbaum reproduzierbar und konsistent mit npm ci im Build.
4. **Andaha.CrossCutting.Application.csproj wird ebenfalls aktualisiert, die Paketreferenz der Services auf Version 1.4.0 bleibt.** – Das Ticket listet die csproj-Updates und stellt nur das Feed-Paket zurück.
5. **Ein Paket, das nicht ohne unverhältnismäßige Anpassung baut, bleibt auf der alten Version und wird mit Begründung dokumentiert.** – AC2 erlaubt ein begründetes Zurückstellen.
6. **Es werden keine neuen Tests geschrieben, nur die bestehenden Suites und ein UI-Smoke-Test laufen.** – Reine Wartungsupdates ohne Verhaltensänderung.
