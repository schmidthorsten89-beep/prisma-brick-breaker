# Prisma – Brick-Breaker

Ein Neon-Brick-Breaker fürs Handy: 8 Level, Power-ups (Breit, Multiball, Laser, Langsam, Klebrig, +1 Leben), Soundeffekte und ein gespeicherter Rekord. Reines HTML/JavaScript, keine Abhängigkeiten.

**Spielen:** https://schmidthorsten89-beep.github.io/prisma-brick-breaker/

## Auf dem Handy installieren

- **Android (Chrome):** Seite öffnen und im Menü auf „App installieren“ tippen (oder im Spiel auf den gleichnamigen Knopf). Oder: Menü ⋮ → „Zum Startbildschirm hinzufügen“.
- **iPhone (Safari):** Seite öffnen, auf das Teilen-Symbol tippen, dann „Zum Home-Bildschirm“.

Danach startet das Spiel als eigene App im Vollbild und läuft auch offline.

## Steuerung

- Irgendwo auf dem Bildschirm wischen: Paddle bewegen
- Loslassen oder tippen: Ball abschießen
- Am PC: Maus oder Pfeiltasten, Leertaste zum Abschießen, P für Pause

## Dateien

- `index.html` – das ganze Spiel
- `manifest.webmanifest`, `sw.js`, `icons/` – damit es sich als App installieren lässt und offline funktioniert

Wenn du das Spiel änderst, erhöhe in `sw.js` die `VERSION`, damit installierte Apps die neue Fassung laden.
