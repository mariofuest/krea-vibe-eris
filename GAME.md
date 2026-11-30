# Game: Netzleitwarte, Team Eris

Shared notes for this team and its AI agents. Agents: read this at the start of every session and keep it short and current.

## Team
- Size: 1 (solo)
- Maren

## Concept
- Arcade-Browserspiel über **Redispatch im deutschen Stromnetz**: Windstrom im Norden, Verbrauch im Süden, dazwischen Engpässe. Der Spieler hält als Netzleitwarte alle Leitungen unter 100 %, ohne Blackout.
- Look: Graphic Recording (Papier, Handschrift „Caveat“, handgezeichnete Icons). Touch first, Hochformat 9:16, Deutsch, kein Sound.
- Physik: Markt nach Merit Order je Netzinsel („Kupferplatte“), dann DC-Lastfluss (Gauß), Tick 100 ms.
- Vollständige Spezifikation: siehe ursprünglichen Prompt (Etappen 1–3). Etappe 1 = Engine + Level 1.

## Controls
- Tippen/Klicken auf eine Leitung: zu-/abschalten (ausgefallene Leitungen nach 10 s Abkühlung wieder zuschalten)
- Taste `D` oder Dreifach-Tipp auf den Titel: Debug-Overlay (MW-Flüsse, Einspeisung, Last)
- Leertaste/P: Pause · `index.html#level1` startet Level 1 direkt

## Files
- `index.html`: **das ganze Spiel in einer Datei** (Wunsch der Spec). Oben im Script zwischen `=== CORE START/END ===`: Netzdaten (`NODES`, `LINES`, `GENS`, `LOADS`), `LEVELS` und Physik – hier wird getunt. Darunter: Texte (`TIPS`), Rendering, Spielablauf, Eingabe.
- `game.json`: title and description for the workshop gallery

## Status
- Etappe 1 fertig: Engine, Level 1 „Erste Schicht“ spielbar, HUD, Pop-outs/Handbuch, Menü, Sterne, localStorage.
- Level 1 Lösungsweg (zum Testen): ~30 s Hamburg–Leipzig zuschalten; nach dem Twist (90 s) Leipzig–Frankfurt zu- und Stuttgart–München abschalten. Hannover–Leipzig ist die Falle.

## Currently working on
- (person / agent: what, which files)

## Ideas / next steps
- Etappe 2: Level 2–4 (Redispatch-Drag, Wind abregeln, Umweg PL/CZ mit Vertrauensbalken, Reserve-Gas), Events Starkwind/Dunkelflaute/Gänsebraten/Phasenschieber.
- Etappe 3: Balancing, mehr Deko und Animationen.
