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
- Tipp auf Leitung: zu-/abschalten (ausgefallene nach 10 s Abkühlung wieder zuschalten). Tipp auf Umweg-Leitung: Umweg PL/CZ auf/zu
- Ziehen von Kohle/Braunkohle (HH, RUH, LEI) zu Gas (FRA, STU, MUC) und halten: Redispatch, 100 MW pro 0,3 s; Gegenrichtung nimmt zurück
- Tipp auf Windpark (NSW, HH): −25 % abregeln; lange drücken: zurücksetzen
- Reservekraftwerk (Level 4) 3,5 s gedrückt halten: startet
- Taste D oder Dreifach-Tipp auf den Titel: Debug-Overlay · Leertaste/P: Pause · index.html#level2 startet Level 2 direkt

## Files
- `index.html`: **das ganze Spiel in einer Datei** (Wunsch der Spec). Oben im Script zwischen `=== CORE START/END ===`: Netzdaten (`NODES`, `LINES`, `GENS`, `LOADS`), `LEVELS` und Physik – hier wird getunt. Darunter: Texte (`TIPS`), Rendering, Spielablauf, Eingabe.
- `game.json`: title and description for the workshop gallery

## Status
- Etappe 1 + 2 fertig: 4 Level, alle Aktionen und Events, Ergebniskarte mit Sternen, Levelauswahl, localStorage.
- Balancing per Simulations-Bot (scratch): ohne Eingreifen Blackout in jedem Level; Bot schafft alle.
  - L1 (90 s, normaler Netzbetrieb, Überlast hält 8 s): erster Engpass ~10 s → Hamburg–Leipzig an; Wartung Leipzig–München (20 s) → Leipzig–Frankfurt an; Wind ×1,45 (42 s) → Stuttgart–München aus; Spätschicht Ruhr +600 MW (64 s) → z. B. Stuttgart–München wieder an. 4 Schaltungen, je Ereignis eine. Hannover–Leipzig bleibt aus (Falle). Keine Kraftwerksausfälle mehr in L1 (Störfälle, kein Alltag).
  - L2 (100 s): Sturmtief (12 s) → Hamburg→Süd verschieben; Wartung Frankfurt–Stuttgart (34 s) → nachregeln; Orkanböen (56 s) → mehr; Sturm zieht ab (78 s) → zurücknehmen (Kosten-Sterne). Toggles allein reichen nicht.
  - L3 (100 s): Orkan (10 s) → Umweg + etwas abregeln; Wartung Leipzig–Frankfurt (32 s) → verschieben; Phasenschieber (54 s) → stärker abregeln; Sturm lässt nach (76 s) → zurücknehmen.
  - L4 (100 s): Dunkelflaute (10 s); Lichterketten (30 s) → Reserve 1; Gänsebraten (52 s) → Reserve 2; Wind zurück (76 s) → Reserven antippen = aus, ggf. abregeln (Reserven im Süden entlasten Nord-Süd-Leitungen).
  - Prüfwerkzeug (scratch): lt.js – nichts tun / Bot / fauler Bot pro Ereignis; Ziel: jedes Ereignis verlangt Reaktion (Blackout oder deutlich weniger Sterne).
- Physik geprüft: Knoten- und Maschenregel (Kirchhoff) exakt erfüllt. Neue Event-Typen: kraftwerk (Ausfall), blitz, wartung (Leitung kehrt danach in vorigen Zustand zurück).
- Kosten-Skala: 1 s Spielzeit = 1 min Netzbetrieb (RULES.TIME_SCALE).
- Etappe 3 (Feinschliff) begonnen: Level-Intros, Blackout-Abdunkeln, Sterne-Animation, kompaktes HUD. Sterne L2/L3 zählen auch Zeit über 100 % (sonst lohnt sich Fahren am Limit).
- Hilfen: Werkzeugleiste über den Knöpfen; Ziehpfeil zeigt grün "hilft" / rot "macht's schlimmer"; nach 3 s Untätigkeit bei roter Leitung konkreter Tipp-Banner (suggest(): schaut 16 s voraus, schlägt die kleinste dauerhaft haltende Schaltung vor, ggf. zwei Leitungen). Ein Bot, der nur den Tipps folgt, schafft L1 mit 3 Schaltungen.
- Frequenz: im ganzen Netz gleich, sinkt nur bei echtem Strommangel (Loss of Load) – Nord-Süd-Engpass ist kein Frequenzproblem.
- Nicht real auf Touch-Gerät getestet (nur Headless-Edge mit simulierten Pointer-Events).

## Currently working on
- (person / agent: what, which files)

## Ideas / next steps
- Etappe 2: Level 2–4 (Redispatch-Drag, Wind abregeln, Umweg PL/CZ mit Vertrauensbalken, Reserve-Gas), Events Starkwind/Dunkelflaute/Gänsebraten/Phasenschieber.
- Etappe 3: Balancing, mehr Deko und Animationen.
