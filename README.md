# MSC Quality of Life
**A gameplay expansion mod for My Summer Car**

[English](#english) | [Deutsch](#deutsch) | [Roadmap](ROADMAP.md)

> **In active development — no public release or download yet.**

## English
MSC Quality of Life expands everyday life in 1990s Finland with interactive garage equipment, electrical installations, household appliances and property upgrades while preserving the original game's hands-on atmosphere.

### Current development features
The first playable feature is the electric garage inspection pit cover:
- Motorized steel slats with a 4.5-second movement cycle and individual slat colors.
- Installable wall switch with four native 8 mm bolts.
- Manually routed electrical cable with eight mounting clips.
- Fuse box, main switch and household electricity connection.
- Green/open, red/closed and flashing movement indicators; lights off without power.
- Motor and switch sounds and animated movement.

Installation, wiring, power and closing were confirmed in earlier in-game tests. The 0.10.6 development build moves unused cable reels to the left bay of the second-highest garage shelf. The 0.10.7 interaction fixes were confirmed in-game. In 0.10.8, left-click installs the wall switch at its bracket. The reel uses native carrying and a visible first-person grip when equipped with F. The Finnish label corrections were confirmed in 0.10.6. The 0.10.8 single-player build was confirmed in-game. Development build 0.11.0 adds a hinged three-circuit cabinet, a second pit switch with its own cable, and a twelve-second emergency opening operated from below. 0.11.1 refines the wall junction and adds a fixed feed into the pit. Either cable reel can be used at either free connection. Standing below the moving slats no longer blocks the cover by itself. 0.11.1 confirmed that the cover can close from inside the pit. Development build 0.11.2 adds local headroom protection, interchangeable switches and wiring before switch mounting. Single-player testing confirmed pit collisions, crouching, loose switches falling and being picked up, the equipped reel and the rectangular junction box in 0.11.2. Development build 0.11.3 keeps migration backups outside the Save Manager world folder, gives the emergency grip priority regardless of power, and corrects cable clips and the floor entry. Development build 0.11.4 adds native metering for actual motor runtime at 500 W by default, configurable travel times, English and German MSCLoader settings, sprint-to-stand with clearance checks, and revised cable brackets. EPC10 preserves installed equipment when Vanilla only reorders the same save records. In-game testing of 0.11.4 confirmed English as the default, German localization, and the settings categories. Development build 0.11.5 reworks both cable routes, the fixed wiring, wall and floor entries, and saddles. Each route keeps eight numbered installation steps and remains compatible with existing EPC10 saves. In 0.11.5, in-game feedback confirmed the general shape and placement of the cable saddles. Development build 0.11.6 adds ribbed conduit, matte saddles with decorative screws, and the missing saddle above the upper switch. The native save and load checks protect EPC10 progress from being replaced when the world cannot be verified. In 0.11.6, an unverified save could stop garage initialization. Build 0.11.7 starts a temporary installation in that case, retains the existing save file, and shows a notice. In-game feedback confirmed that the temporary installation appears. Build 0.11.8 fixes the cable saddle mesh defect that produced large stray triangles and checks world identity earlier in the native Continue flow. Existing unmatched save data remains protected. In-game feedback confirmed the corrected 0.11.8 cable geometry and appearance. In-game feedback on 0.11.9 reported that both brackets still looked offset and performance remained low. Build 0.11.10 repositions both switch assemblies against the measured walls, retains the right-hand saddle and returns to simple cable geometry. Cable renderers are consolidated and an aiming raycast now runs only when a plausible target is in range. Single-player feedback confirmed both bracket positions, improved performance and basic operation in 0.11.10. Build 0.11.11 preserves the binding of a verified world when Vanilla rewrites its save during Continue, even across a restart without another toilet save. Offline regression tests exercise this path. Build 0.11.12 stores a world key through MSCLoader and uses it to load single-player progress independently of changes to the Vanilla save. A valid older file without a verified world association is backed up before the first replacement, so it no longer blocks new progress. Offline tests cover consecutive saves and separate profile folders. In-game verification of the full save and restart cycle, including optional Save Manager 0.1.13 profiles, is pending.

In-game feedback confirmed that the fully installed pit cover persisted with 0.11.12. Development build 0.12.0 adds a standalone single-player boat upgrade. The original gear selector gains a second forward gear with a default target speed increase of 35%, reduced launch thrust, load-dependent stalling and dynamic engine pitch using the original motor audio. The boat upgrade stays inactive during SummerSync sessions. Testing with 0.12.0 confirmed second gear selection but found no change in propulsion or sound. The first engine start was replacing the modified PlayMaker actions. The 0.12.1 hotfix connects to the live motor actions after native activation. In-game feedback confirmed that the boat upgrade works in 0.12.1. Build 0.12.2 raises the default minimum speed in second gear to 50% of first gear top speed and applies 10% more fuel consumption at the same engine RPM. The default second-gear top speed target stays at +35%. The 0.12.2 boat upgrade was confirmed in-game.

Build 0.13.0 makes the white double bed in the main bedroom usable through the original sleep interaction. It follows one shared lying position like the blue bed and uses the existing SummerSync sleep flow for hosts and guests. Single-player testing confirmed the white bed works in-game. Multiplayer testing remains pending.

### In development: 0.14.0 — KOTI & KORJAAMO

Development build 0.14.0 integrates the 1995 mail-order catalog. The physical catalog starts on the living-room table. Its reader offers 42 pages with 73 products across five categories in English and German. Selection, quantities and the total in Finnish marks are available to test. Catalog position and selection use the current world's MSCLoader save. SummerSync support coordinates reading access and shared choices through the host. Single-player and multiplayer playtests are pending. Ordering, payment and delivery are planned for Phase 4.

The first 0.14.0 in-game test stopped because the catalog was missing from the table. The single-player catalog used the Wheel collision layer, which ignores the table's Parts layer in Unity. Hotfix 0.14.1 uses a layer that collides with the table and repairs matching misplaced saves while retaining product selections. The follow-up in-game test and the SummerSync playtest are pending.

### Planned expansions
- Garage: powered doors, lighting, ventilation, roof windows and workshop equipment.
- Electrical infrastructure: sockets, extension reels, power strips, expandable fuse panels, meters, timers and backup power.
- Compressed air tools, tire pressure, cleaning equipment, engine handling and vehicle supports.
- Household appliances, answering machine and comfort features.
- Garden equipment, outdoor lighting, gates, furniture, carports and building kits.
- Purchasable equipment, consumables, spare parts, maintenance and deliveries.

Existing vanilla mechanics and items will be reused wherever practical. New equipment should have a meaningful gameplay function.

### Compatibility and availability
Single-player is the initial testing focus. The SummerSync integration synchronizes the host’s installation and ownership state. Multiplayer testing of 0.13.0 is pending. Replacement with a purchased vanilla fuse is handled locally by the solo player or host. This is an unofficial mod, not affiliated with the original game's developers.

**No downloadable DLL, installer or public release is available yet.** Release files and installation instructions will follow when ready. See the [Roadmap](ROADMAP.md) for detailed progress. Long-term features are not promised for the first release.

---

## Deutsch
MSC Quality of Life erweitert den Alltag im Finnland der 1990er-Jahre um interaktive Werkstattausstattung, Elektroinstallationen, Haushaltsgeräte und Grundstückserweiterungen. Die handwerkliche Atmosphäre des Originalspiels bleibt das Vorbild.

### Aktueller Entwicklungsstand
Die erste spielbare Funktion ist die elektrische Garagengrubenabdeckung:
- Motorisierte Stahllamellen mit 4,5 Sekunden Bewegungszeit und individuellen Lamellenfarben.
- Montierbarer Wandschalter mit spieltypischen 8-mm-Schrauben.
- Manuell verlegbares Stromkabel mit acht Befestigungsclips.
- Sicherungskasten, Hauptschalter und Hausstromanschluss.
- Grün bei geöffnetem Zustand, Rot bei geschlossenem Zustand, blinkende Anzeige während der Bewegung; ohne Strom bleiben die Anzeigen aus.
- Motor- und Schaltergeräusche sowie animierte Bewegung.

Montage, Verkabelung, Stromversorgung und Schließen wurden in früheren Versionen im Spiel bestätigt. Die Entwicklungsversion 0.10.6 platziert unbenutzte Kabelrollen links auf dem zweithöchsten Garagenregal. Die Interaktionskorrekturen von 0.10.7 wurden im Spiel bestätigt. In 0.10.8 montiert Linksklick den Wandschalter an der Halterung. Die Rolle nutzt natives Tragen und ist beim Ausrüsten mit F in der Ego-Ansicht sichtbar. Die korrigierten finnischen Beschriftungen wurden in 0.10.6 bestätigt. 0.10.8 wurde im Einzelspieler bestätigt. Der Entwicklungsbuild 0.11.0 ergänzt einen Kasten mit Klappdeckel und drei Stromkreisen, einen zweiten Grubenschalter mit eigener Leitung und eine zwölfsekündige Notöffnung von unten. 0.11.1 überarbeitet die Abzweigdose und führt eine feste Zuleitung in die Grube. Beide Kabelrollen passen an jeden freien Anschluss. Die bloße Anwesenheit unter den Lamellen sperrt die Abdeckung nicht mehr. Das Schließen aus der Grube wurde mit 0.11.1 bestätigt. Der Entwicklungsbuild 0.11.2 ergänzt lokalen Kopfschutz, austauschbare Schalter und Kabelverlegung vor der Schaltermontage. Grubenkollision, Ducken, Herunterfallen und Aufheben loser Schalter, die ausgerüstete Kabelrolle und der rechteckige Wandkasten wurden mit 0.11.2 im Einzelspieler bestätigt. Der Entwicklungsbuild 0.11.3 lagert Migrationssicherungen außerhalb des Save-Manager-Weltordners, gibt dem Notgriff unabhängig von der Spannung Vorrang und korrigiert Kabelschellen und Bodendurchführung. Entwicklungsbuild 0.11.4 ergänzt die native Abrechnung der tatsächlichen Motorlaufzeit bei standardmäßig 500 W, einstellbare Fahrzeiten, englische und deutsche MSCLoader-Einstellungen, Aufstehen per Sprinttaste bei freiem Platz und korrigierte Kabelhalterungen. EPC10 erhält den Montagezustand, wenn Vanilla dieselben Speicherdatensätze lediglich umsortiert. Englisch als Standardsprache, die deutsche Übersetzung und die Einstellungskategorien wurden mit 0.11.4 im Spiel bestätigt. Entwicklungsbuild 0.11.5 überarbeitet beide Kabeltrassen, die fest installierten Leitungen, Wand- und Bodendurchführungen sowie die Schellen. Je Trasse bleiben acht nummerierte Verlegeschritte und die Kompatibilität mit vorhandenen EPC10-Spielständen erhalten. Form und Position der Schellen aus 0.11.5 wurden im Spiel grundsätzlich bestätigt. Entwicklungsbuild 0.11.6 ergänzt geriffelte Schutzmäntel, matte Schellen mit dekorativen Schrauben und die fehlende Schelle am oberen Schalter. Die Prüfung beim nativen Speichern und Laden schützt EPC10-Fortschritt vor Überschreiben, wenn die Weltzuordnung ungeklärt ist. In 0.11.6 konnte eine ungeklärte Weltzuordnung den Garagenaufbau abbrechen. 0.11.7 startet in diesem Fall eine temporäre Anlage mit sichtbarem Hinweis und schützt die vorhandene Mod-Datei. Die temporäre Anlage erscheint laut Spieltest. Build 0.11.8 korrigiert die langen Dreiecksspitzen der Kabelschellen und prüft die Weltzuordnung früher im nativen Continue-Ablauf. Bereits ungeklärte Mod-Daten bleiben geschützt. Die korrigierte Kabelgeometrie und Kabeloptik von 0.11.8 wurden im Spiel bestätigt. Im Spiel wirkten die Halterungen mit 0.11.9 weiterhin abgesetzt und die Bildrate blieb niedrig. In 0.11.10 rücken beide Schalter samt Trägern an die gemessene Wand. Die rechte Schelle bleibt erhalten. Die Kabel verwenden wieder einfache Geometrie, mehrere Renderer wurden zusammengefasst und der Sichtstrahl wird erst bei einem plausiblen Ziel ausgelöst. Im Einzelspieler wurden beide Schalterpositionen, die verbesserte Performance und die grundlegende Bedienung mit 0.11.10 bestätigt. 0.11.11 erhält die Zuordnung einer verifizierten Welt bei Änderungen der nativen Datei während Continue auch über einen Neustart ohne erneutes Toilettenspeichern hinweg. Offline-Regressionstests decken diesen Ablauf ab. 0.11.12 hinterlegt eine Weltkennung über MSCLoader und lädt den Einzelspieler-Fortschritt damit unabhängig von Änderungen des Vanilla-Spielstands. Gültige Altdaten ohne sicheren Weltnachweis werden vor dem ersten Ersetzen gesichert und blockieren neuen Fortschritt nicht mehr. Offline-Tests decken mehrere Speicherzyklen und getrennte Profilordner ab. Die Ingame-Abnahme des vollständigen Speicherzyklus mit Neustart und der optionalen Profile mit Save Manager 0.1.13 steht aus.

Im Spiel wurde bestätigt, dass die vollständig montierte Grubenabdeckung mit 0.11.12 gespeichert blieb. Entwicklungsbuild 0.12.0 ergänzt ein eigenständiges Boots-Upgrade für den Einzelspieler. Der originale Schalthebel erhält einen zweiten Vorwärtsgang mit standardmäßig 35 % höherer Zielgeschwindigkeit, geringerem Anfahrschub, lastabhängigem Abwürgen und dynamischer Tonhöhe der originalen Motorgeräusche. In SummerSync-Sitzungen bleibt das Boots-Upgrade inaktiv. Im Spiel ließ sich der zweite Gang mit 0.12.0 auswählen, ohne Schub oder Geräusch zu ändern. Beim ersten Motorstart ersetzte PlayMaker die modifizierten Aktionen. 0.12.1 bindet den Schub nach der nativen Aktivierung an die live verwendeten Motoraktionen. Die Grundfunktion des Boots-Upgrades mit 0.12.1 wurde im Spiel bestätigt. 0.12.2 erhöht das Standard-Mindesttempo im zweiten Gang auf 50 % der Höchstgeschwindigkeit im ersten Gang und setzt bei gleicher Drehzahl 10 % Mehrverbrauch an. Die angestrebte Höchstgeschwindigkeit im zweiten Gang bleibt standardmäßig bei +35 %. Das Boots-Upgrade mit 0.12.2 wurde im Spiel bestätigt.

0.13.0 macht das weiße Doppelbett im großen Schlafzimmer über die native Schlafinteraktion benutzbar. Es verwendet eine gemeinsame Liegeposition wie das blaue Bett und nutzt den vorhandenen SummerSync-Schlafablauf für Host und Mitspieler. Die Funktion des weißen Betts wurde im Einzelspieler bestätigt. Multiplayer-Tests stehen weiterhin aus.

### In Entwicklung: 0.14.0 — KOTI & KORJAAMO

Entwicklungsbuild 0.14.0 integriert den Versandkatalog von 1995. Der physische Katalog liegt anfangs auf dem Wohnzimmertisch. Die Leseansicht enthält 42 Seiten mit 73 Artikeln in fünf Kategorien auf Englisch und Deutsch. Auswahl, Mengen und die Summe in Finnmark sind testbar. Position und Auswahl werden über MSCLoader in der jeweiligen Welt gespeichert. Die SummerSync-Anbindung koordiniert Lesezugriff und gemeinsame Auswahl über den Host. Einzelspieler- und Multiplayer-Spieltests stehen aus. Bestellungen, Bezahlung und Lieferungen sind für Phase 4 vorgesehen.

Der erste Ingame-Test mit 0.14.0 wurde abgebrochen, weil der Katalog auf dem Tisch fehlte. Im Einzelspieler verwendete er den Kollisionslayer Wheel, der den Parts-Layer des Tisches in Unity ignoriert. Hotfix 0.14.1 verwendet einen Layer mit Tischkollision und korrigiert passende fehlerhafte Speicherpositionen unter Erhalt der Produktauswahl. Die erneute Ingame-Abnahme und der SummerSync-Spieltest stehen aus.

### Geplante Erweiterungen
- Garage: elektrische Tore, Beleuchtung, Lüftung, Dachfenster und Werkstattausstattung.
- Elektrik: Steckdosen, Kabeltrommeln, Steckdosenleisten, erweiterbare Sicherungskästen, Messgeräte, Zeitschaltuhren und Notstrom.
- Druckluftwerkzeuge, Reifendruck, Reinigungsgeräte, Motorheber und Fahrzeugstützen.
- Haushaltsgeräte, Anrufbeantworter und Komfortfunktionen.
- Garten, Außenbeleuchtung, Grundstückstore, Möbel, Carports und Bausätze.
- Kaufbare Geräte, Verbrauchsmaterialien, Ersatzteile, Wartung und Lieferungen.

Vorhandene Gegenstände und Mechaniken werden nach Möglichkeit weiterverwendet. Neue Geräte sollen einen tatsächlichen spielerischen Nutzen haben.

### Kompatibilität und Verfügbarkeit
Der Testfokus liegt zunächst auf dem Einzelspieler. Die SummerSync-Anbindung überträgt Montagezustand und Besitz vom Host. Multiplayer-Tests mit 0.13.0 stehen aus. Gekaufte Original-Sicherungen setzt der lokale Solo-Spieler oder Host ein. Dies ist eine inoffizielle Mod ohne Verbindung zu den Entwicklern des Originalspiels.

**Aktuell gibt es keinen Download, keine DLL und keinen öffentlichen Release.** Installationsanleitungen und Release-Dateien folgen erst dann.

Die [Roadmap](ROADMAP.md) enthält den detaillierten Fortschritt. Langfristige Funktionen sind nicht automatisch Bestandteil des ersten Releases.
