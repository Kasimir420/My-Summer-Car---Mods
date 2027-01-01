# Roadmap

[README](README.md) | [English](#english) | [Deutsch](#deutsch)

## English

Checked items indicate implemented development features, not a released or fully validated build. Unchecked items are planned or require further testing. The roadmap includes both near-term and long-term work. Prices and technical details remain provisional.

### Garage and pit cover

- [x] Motorized pit cover, colored steel slats, 4.5-second movement
- [x] Mountable switch, four 8 mm bolts, manual wiring and eight clips
- [x] House power, fuse box, indicators and sounds; closing tested
- [x] Detailed switch, fuse box and cable models, wall alignment and corrected label orientation
- [x] Shelf relocation and two-stage grip for the reel, native carrying, left-click wall switch mounting and first-person reel equip
- [x] Single-player verification of switch mounting and reel handling in 0.10.8
- [x] Second pit switch inside the pit opposite the stairs, with its own manually routed cable reel
- [x] Manual emergency opening from inside the pit
- [x] Interchangeable cable reels, fixed pit feed and travel-based obstruction checks
- [x] Interchangeable switches, wiring before mounting and local headroom protection
- [x] Pit collision and crouch behavior confirmed in single-player with 0.11.2
- [x] Power-independent emergency opening, cable clip alignment and flush floor entry implemented in 0.11.3
- [x] EPC9 migration with backups outside managed worlds verified offline
- [x] Actual motor runtime and host-authoritative travel duration verified offline in 0.11.4
- [x] EPC10 record ordering and migration verified offline
- [x] English and German native settings, sprint-to-stand and revised cable brackets implemented
- [x] English default, German localization and settings categories confirmed in-game with 0.11.4
- [x] Reworked cable geometry and eight distinct installation targets per route checked offline in 0.11.5
- [x] EPC10 world verification and full and partial installations exercised across fresh test processes
- [x] Ribbed conduit, small saddle screws and the extra garage-switch saddle implemented
- [x] Garage initialization with protected save data checked against both 0.11.6 and 0.11.7 offline
- [x] Cable saddle spike regression reproduced and corrected in the managed mesh buffers
- [x] Corrected cable geometry and appearance confirmed in-game with 0.11.8
- [x] Wall fit, right-hand cable saddle and distant mesh budget checked offline with 0.11.9
- [x] Repositioned switch assemblies, simple cable meshes and fewer renderers verified offline with 0.11.10
- [x] Both bracket positions and improved performance confirmed in-game with 0.11.10
- [x] Verified native save binding across fresh processes and atomic update failures checked offline with 0.11.11
- [x] Single-player world keys via MSCLoader, legacy backup and repeated independent process restarts checked offline with 0.11.12
- [x] Persistence of the fully installed pit cover confirmed in-game with 0.11.12
- [ ] Verify the full save and restart cycle with optional Save Manager 0.1.13 profiles in-game
- [ ] Verify SummerSync in-game in a later test phase
- [ ] Validate vehicle loads, obstacle detection, opening safety and save/load
- [ ] Powered roof window
- [ ] Powered garage door, workshop lighting and ventilation

### Boat

- [x] Native second forward gear, engine shutdown path and two-language settings checked offline in 0.12.0
- [x] Second gear selection confirmed in-game with 0.12.0
- [x] Engine-start action reload reproduced offline and live propulsion binding corrected in 0.12.1
- [x] Basic boat upgrade confirmed in-game with 0.12.1
- [x] Higher minimum speed, low-speed stalling and configurable native fuel consumption checked offline in 0.12.2
- [x] Boat upgrade confirmed in-game with 0.12.2

### Electrical infrastructure

- [x] Three fuse positions, cabinet status indicator and host-side integration for purchased Teimo fuses
- [ ] Verify Teimo replacement in-game and validate the SummerSync cabinet state

- [ ] Shared electrical network, power consumption, overloads and vanilla fuse integration
- [ ] Sockets, extension cable reels, power strips and expandable fuse panels
- [ ] Backup generator, timers and power consumption meter
- [ ] Portable work light with independently selectable rechargeable battery and disposable R20 batteries; no automatic switching
- [ ] Removable rechargeable battery, charger and replacement batteries
- [ ] Electric drill and additional mountable smoke detectors

### Workshop and compressed air

- [ ] Compressor with tank, pressure gauge, automatic refill and power draw
- [ ] Air hose reel, impact wrench, tire inflator and blow gun
- [ ] Individual tire pressures, inflation/deflation, grip, rolling resistance, wear and Fleetari integration
- [ ] Premium hydraulic engine crane, rotating engine stand and mobile tool trolley
- [ ] Parts washer with cleaning fluids and pump; workshop vacuum with filter and bag
- [ ] Bench vise and adjustable locking axle stands
- [ ] Long-term: vehicle lift, tire changer, welder, overhead crane and engine diagnostics

### Home and comfort

- [x] Native sleep interaction added to the white double bed in 0.13.0
- [x] White bed confirmed in single-player with 0.13.0
- [ ] Verify all white/blue bed combinations with SummerSync

- [ ] Coffee machine, microwave, kettle, digital alarm clock and desk fan
- [ ] Electric shutters, freezer, dishwasher and garage refrigerator
- [ ] Answering machine recording missed NPC calls
- [ ] Long-term analog security cameras

### Garden and property

- [ ] Large charcoal grill station using vanilla charcoal
- [ ] Pressure washer, garden hose reel, water pump and sprinkler
- [ ] Driveway lighting, electric property gate and weather station
- [ ] Garden shed, carport and garden furniture kits with manual assembly and drill use

### Economy, maintenance and shared systems

- [x] KOTI & KORJAAMO: physical 3D design and interactive browser prototype approved (73 planned products, five categories; design only)
- [x] 0.14.0: physical catalog and bilingual interactive reading view
- [x] World-specific persistence, exclusive reading access and shared selection implemented for SummerSync
- [x] 0.14.1: fix missing catalog reported in the first 0.14.0 playtest. Wheel ignored the table's Parts collision layer.
- [x] 0.14.1 single-player confirmed table placement, closed model, pickup, drop, reader opening and navigation.
- [x] 0.14.2 implements physical opening, closing and page turns, and resolves the shared ESC press.
- [x] 0.14.2 single-player feedback confirms the tested catalog functions and the ESC fix.
- [x] 0.14.3 implements a fixed full-screen frame and complete two-sided page turns.
- [x] 0.14.3 single-player playtest accepted the fixed frame and complete page turn.
- [x] 0.14.4 applies the final visual polish with a 650 ms turn, fine paper edges and subtle shadows.
- [x] 0.14.4 accepted in single-player. Catalog Phase 3 is complete in single-player.
- [ ] Additional persistence, inventory and SummerSync playtests.
- [x] Phase 4 native mechanics examined offline.
- [x] Independent checkout selection, DEV packaging and price binding approved.
- [x] 0.15.0 implements the DEV ordering, payment and delivery chain.
- [x] 0.15.0 single-player confirmed DEV quantities, pricing and persistence. Pickup, equip and envelope placement were reported as blocked.
- [x] 0.15.1 single-player confirmed selection, pricing, saved choices and envelope creation. Pickup blocked the downstream delivery test.
- [x] 0.15.2 uses native local envelope pickup and fixes the catalog to the living-room table. Legacy selections migrate.
- [x] In the 0.15.2 single-player test the catalog was invisible. 0.15.3 separates the visible model from the reading trigger on the culled layer.
- [x] 0.15.3 single-player confirmed stationary reading and two envelopes through pickup, drop, re-pick and posting.
- [x] 0.15.4 adds opt-in delivery diagnostics and event logs on the vanilla delivery clock.
- [x] 0.15.5 adds optional 120-second DEV delivery for newly posted catalog orders. In-game verification is pending.
- [x] 0.15.6 confirms native order ringing, mirrors the chosen invoice at the original checkout, and adds a custom icon and startup probes. Verify ringing, checkout and startup in-game.
- [x] 0.15.7 groups native calls by submitted order IDs, bounds retries, restores pending notifications and logs startup timing before settings load. In-game verification is pending.
- [x] 0.15.8 isolates native order requests, acknowledges the original ring sound and cancels the request for paid groups. Fresh-world delivery, notification and SummerSync tests remain pending.
- [x] 0.15.9 uses 20 seconds for newly posted DEV orders and caps the native wait for exclusive KOTI calls at five scaled seconds. Actual call timing and SummerSync remain unconfirmed in-game.
- [x] 0.15.10 adds the standalone native phone diagnostic and Vanilla parcel pickup classification. Verify separately before reconnecting orders to a different telephone path.
- [ ] Verify arrival, phone handoff, payment and pickup in single-player, then test SummerSync.
- [ ] Ordering, payment, delivery and balanced prices in Finnish markka
- [ ] Implement and add individual products; unfinished products remain placeholders during development
- [ ] Deferred: update the original garage catalog while keeping it stationary and preserving vanilla ordering
- [ ] Deferred: inventory-mod compatibility refinements for existing cable reels and switches
- [ ] Shared dirt, dust, oil, cleaning and water supply simulation
- [ ] Device wear, repairs, energy storage and assembly system
- [ ] Consumables: cleaning fluid, degreaser, vacuum filters/bags, compressor and hydraulic oil, welding wire
- [ ] Spare parts: tubes, motors, fan motors, switches, cables, generator spark plugs/filters, air hoses, drill bits and mounting hardware
- [ ] Verify vanilla items and mechanics before implementation; avoid duplicate jacks, extinguishers and unnecessary screw trays; defer garage heating

### Compatibility and release

- [ ] Validate safe single-player persistence and migration without modifying unrelated save data
- [x] SummerSync integration for host-authoritative installation, power, movement, ownership, grip state and late joining
- [ ] Test SummerSync in-game with matching builds
- [ ] Regression testing, performance, installation guide and first public release

---

## Deutsch

Abgehakte Punkte sind implementierte Entwicklungsfunktionen, keine veröffentlichten oder vollständig validierten Funktionen. Offene Punkte sind geplant oder benötigen weitere Tests. Die Roadmap umfasst kurz- und langfristige Vorhaben. Preise und technische Details sind vorläufig.

### Garage und Grubenabdeckung

- [x] Motorisierte Grubenabdeckung, farbige Stahllamellen, 4,5 Sekunden Bewegungszeit
- [x] Montierbarer Schalter, vier 8-mm-Schrauben, manuelle Verkabelung und acht Clips
- [x] Hausstrom, Sicherungskasten, Anzeigen und Geräusche; Schließen getestet
- [x] Detaillierte Modelle für Schalter, Sicherungskasten und Kabel, wandnahe Führung und korrigierte Beschriftungen
- [x] Neuer Regalplatz und zweistufiger Griff für die Kabelrolle, natives Tragen, Schalter-Montage per Linksklick und sichtbares Ausrüsten der Rolle
- [x] Schalter-Montage und Rollengriff in 0.10.8 im Einzelspieler bestätigt
- [x] Zweiter Schalter in der Grube gegenüber der Treppe mit eigener, manuell verlegbarer Kabelrolle
- [x] Manuelle Notöffnung aus der Grube
- [x] Austauschbare Kabelrollen, feste Zuleitung zur Grube und Hindernisprüfung im Fahrweg
- [x] Austauschbare Schalter, Verkabelung vor der Montage und lokaler Kopfschutz
- [x] Grubenkollision und Duckstufen mit 0.11.2 im Einzelspieler bestätigt
- [x] Stromunabhängige Notöffnung, ausgerichtete Kabelschellen und bündige Bodendurchführung in 0.11.3 umgesetzt
- [x] EPC9-Migration mit Sicherungen außerhalb verwalteter Welten offline geprüft
- [x] Tatsächliche Motorlaufzeit und vom Host vorgegebene Fahrzeit in 0.11.4 offline geprüft
- [x] Sortierunabhängige EPC10-Datensätze und Migration offline geprüft
- [x] Englische und deutsche native Einstellungen, Aufstehen per Sprinttaste und korrigierte Kabelhalterungen implementiert
- [x] Englische Standardsprache, deutsche Übersetzung und Kategorien mit 0.11.4 im Spiel bestätigt
- [x] Überarbeitete Kabelgeometrie und acht getrennte Verlegeziele je Trasse mit 0.11.5 offline geprüft
- [x] EPC10-Weltzuordnung sowie fertige Anlagen und Teilmontage in neu gestarteten Testprozessen geprüft
- [x] Wellrohr, kleine Befestigungsschrauben und zusätzliche Schelle am Garagenschalter umgesetzt
- [x] Garagenaufbau bei geschützten Montagedaten offline gegen 0.11.6 und 0.11.7 geprüft
- [x] Dreiecksspitzen der Kabelschellen in den verwalteten Mesh-Puffern reproduziert und korrigiert
- [x] Korrigierte Kabelgeometrie und -optik mit 0.11.8 im Spiel bestätigt
- [x] Wandanschluss, rechte Kabelschelle und Distanz-Meshes mit 0.11.9 offline geprüft
- [x] Versetzte Schalterbaugruppen, einfache Kabelgeometrie und weniger Renderer mit 0.11.10 offline geprüft
- [x] Beide Schalterpositionen und verbesserte Performance mit 0.11.10 im Spiel bestätigt
- [x] Verifizierte Weltzuordnung über Prozessneustarts und fehlgeschlagene atomare Schreibvorgänge mit 0.11.11 offline geprüft
- [x] Einzelspieler-Weltkennung über MSCLoader, Altsicherung und wiederholte Prozessneustarts mit 0.11.12 offline geprüft
- [x] Speicherung der vollständig montierten Grubenabdeckung mit 0.11.12 im Spiel bestätigt
- [ ] Vollständigen Speicherzyklus und Neustart mit optionalen Save Manager 0.1.13-Profilen im Spiel prüfen
- [ ] SummerSync in einer späteren Testphase im Spiel prüfen
- [ ] Fahrzeugbelastung, Hinderniserkennung, Öffnungssicherheit und Speicherung prüfen
- [ ] Elektrisches Dachfenster
- [ ] Elektrisches Garagentor, Werkstattbeleuchtung und Lüftung

### Boot

- [x] Zweiten Vorwärtsgang am nativen Schalthebel, Abschaltpfad und zweisprachige Einstellungen mit 0.12.0 offline geprüft
- [x] Wahl des zweiten Gangs mit 0.12.0 im Spiel bestätigt
- [x] Neuladen der Aktionen beim Motorstart offline reproduziert und Schubanbindung mit 0.12.1 korrigiert
- [x] Grundfunktion des Boots-Upgrades mit 0.12.1 im Spiel bestätigt
- [x] Höheres Mindesttempo, Abwürgen bei Restfahrt und einstellbaren nativen Kraftstoffverbrauch mit 0.12.2 offline geprüft
- [x] Boots-Upgrade mit 0.12.2 im Spiel bestätigt

### Elektrische Infrastruktur

- [x] Drei Sicherungsplätze, Statusanzeige und Host-Anbindung für gekaufte Teimo-Sicherungen
- [ ] Teimo-Ersatz im Spiel und Kastenzustand mit SummerSync prüfen

- [ ] Gemeinsames Stromnetz, Verbrauch, Überlastung und Original-Sicherungen
- [ ] Steckdosen, Kabeltrommeln, Steckdosenleisten und Sicherungskastenerweiterung
- [ ] Notstromgenerator, Zeitschaltuhren und Verbrauchsmessgerät
- [ ] Tragbarer Baustrahler mit getrennt wählbarem Akku- und R20-Batteriebetrieb; kein automatischer Wechsel
- [ ] Herausnehmbarer Akku, Ladegerät und Ersatzakkus
- [ ] Elektrische Bohrmaschine und zusätzliche montierbare Rauchmelder

### Werkstatt und Druckluft

- [ ] Kompressor mit Tank, Manometer, automatischer Nachfüllung und Stromverbrauch
- [ ] Druckluftschlauchtrommel, Schlagschrauber, Reifenfüllgerät und Ausblaspistole
- [ ] Individueller Reifendruck, Befüllen/Ablassen, Grip, Rollwiderstand, Verschleiß und Fleetari-Integration
- [ ] Premium-Motorheber, drehbarer Motorständer und mobiler Werkzeugwagen
- [ ] Teilewaschbecken mit Reinigungsmitteln und Pumpe; Werkstattsauger mit Filter und Beutel
- [ ] Schraubstock und ausfahrbare verriegelbare Unterstellböcke
- [ ] Langfristig: Hebebühne, Reifenmontiermaschine, Schweißgerät, Deckenkran und Motordiagnosestation

### Haus und Wohnkomfort

- [x] Native Schlafinteraktion am weißen Doppelbett in 0.13.0 umgesetzt
- [x] Weißes Bett mit 0.13.0 im Einzelspieler bestätigt
- [ ] Alle Kombinationen mit dem blauen Bett in SummerSync prüfen

- [ ] Kaffeemaschine, Mikrowelle, Wasserkocher, digitaler Wecker und Tischventilator
- [ ] Elektrische Rollläden, Gefriertruhe, Geschirrspüler und Garagenkühlschrank
- [ ] Anrufbeantworter für verpasste NPC-Anrufe
- [ ] Langfristig analoge Überwachungskameras

### Garten und Grundstück

- [ ] Große Grillstation mit Original-Grillkohle
- [ ] Hochdruckreiniger, Gartenschlauchtrommel, Wasserpumpe und Gartenregner
- [ ] Einfahrtbeleuchtung, elektrisches Grundstückstor und Wetterstation
- [ ] Gartenhaus-, Carport- und Gartenmöbel-Bausätze mit manueller Montage und Bohrmaschine

### Wirtschaft, Wartung und gemeinsame Systeme

- [x] KOTI & KORJAAMO: physisches 3D-Design und interaktiver Browserprototyp abgenommen (73 geplante Produkte, fünf Kategorien; nur Design)
- [x] 0.14.0: physischer Katalog und zweisprachige interaktive Leseansicht
- [x] Weltbezogene Speicherung, exklusiver Lesezugriff und gemeinsame Auswahl für SummerSync implementiert
- [x] 0.14.1: fehlenden Katalog aus dem ersten Spieltest mit 0.14.0 korrigiert. Wheel ignorierte den Parts-Kollisionslayer des Tisches.
- [x] 0.14.1 im Einzelspieler bestätigt: Tischposition, geschlossenes Modell, Aufheben, Ablegen, Leseansicht und Blättern.
- [x] 0.14.2 implementiert Öffnen, Schließen und Umblättern am Modell und behebt den gemeinsamen ESC-Tastendruck.
- [x] Einzelspieler-Feedback zu 0.14.2 bestätigt die getesteten Katalogfunktionen und den ESC-Hotfix.
- [x] 0.14.3 implementiert einen festen Rahmen in der Vollbildansicht und vollständiges beidseitiges Umblättern.
- [x] Fester Rahmen und vollständiges Umblättern mit 0.14.3 im Einzelspieler abgenommen.
- [x] 0.14.4 ergänzt 650 ms Umblätterdauer, feine Papierkanten und dezente Schatten.
- [x] 0.14.4 im Einzelspieler abgenommen. Katalogphase 3 ist im Einzelspieler abgeschlossen.
- [ ] Weitere Spieltests für Speicherung, Inventare und SummerSync.
- [x] Native Mechaniken für Phase 4 offline untersucht.
- [x] Einzelauswahl an der Kasse, DEV-Verpackung und Preisbindung freigegeben.
- [x] 0.15.0 implementiert die Bestell-, Bezahl- und Lieferkette für den DEV-Artikel.
- [x] Einzelspieler-Test mit 0.15.0 bestätigt DEV-Mengen, Preise und Speicherung. Aufnahme, Ausrüsten und Umschlagplatzierung schlugen im Test fehl.
- [x] Im Einzelspieler mit 0.15.1 wurden Auswahl, Preise, Speicherung und Umschlagerstellung bestätigt. Die fehlerhafte Aufnahme blockierte den Test der Lieferkette.
- [x] 0.15.2 bindet lokale Umschläge an die native Aufnahme und fixiert den Katalog auf dem Wohnzimmertisch. Alte Auswahlen werden übernommen.
- [x] Im Einzelspieler-Test mit 0.15.2 war der Katalog unsichtbar. 0.15.3 trennt das sichtbare Modell vom Lesecollider auf dem ausgeblendeten Layer.
- [x] 0.15.3 im Einzelspieler bestätigt: stationäres Lesen, Aufnehmen, Ablegen, erneutes Aufnehmen und Einwerfen zweier Umschläge.
- [x] 0.15.4 ergänzt optionale Lieferdiagnose und Ablaufmeldungen auf Basis der Vanilla-Lieferuhr.
- [x] 0.15.5 ergänzt optionale DEV-Schnelllieferung mit 120 skalierten Sekunden für neu eingeworfene Katalogbestellungen. Der Ingame-Test steht aus.
- [x] 0.15.6 bestätigt natives Klingeln, zeigt die gewählte Rechnung an der Originalkasse und ergänzt Mod-Icon und Ladezeitmessungen. Telefon, Kasse und Start im Spiel prüfen.
- [x] 0.15.7 gruppiert native Anrufe nach angefragten Bestell-IDs, begrenzt Wiederholungen, merkt offene Anrufe erneut vor und protokolliert die Startzeit vor dem Laden der Einstellungen. Ingame-Abnahme steht aus.
- [x] 0.15.8 trennt Bestellanfragen vom Vanilla-Flag, bestätigt den originalen Klingelton und verwirft Anfragen bezahlter Gruppen. Liefer-, Anruf- und SummerSync-Tests mit dem neuen Build stehen aus.
- [x] 0.15.9 verkürzt neue DEV-Lieferungen auf 20 skalierte Sekunden und begrenzt die native Wartephase reiner KOTI-Anrufe auf fünf. Anrufdauer und SummerSync sind im Spiel noch zu prüfen.
- [x] 0.15.10 ergänzt den isolierten nativen Telefontest und die Vanilla-Paketaufnahme. Beide getrennt im Spiel prüfen, bevor Bestellungen mit einem anderen Telefonpfad verbunden werden.
- [ ] Ankunft, Telefonübergabe, Zahlung und Abholung im Einzelspieler prüfen, danach SummerSync testen.
- [ ] Bestellungen, Bezahlung, Lieferungen und ausgewogene Preise in Finnmark
- [ ] Einzelne Produkte entwickeln und ergänzen; unfertige Produkte bleiben während der Entwicklung Platzhalter
- [ ] Zurückgestellt: stationären Originalkatalog in der Garage bei unverändertem Bestellsystem überarbeiten
- [ ] Zurückgestellt: Inventar-Mod-Kompatibilität bestehender Kabelrollen und Schalter verbessern
- [ ] Gemeinsame Schmutz-, Staub-, Öl-, Reinigungs- und Wassersimulation
- [ ] Geräteverschleiß, Reparaturen, Energiespeicher und Montagesystem
- [ ] Verbrauchsmaterial: Teilereiniger, Entfetter, Staubsaugerfilter/-beutel, Kompressor- und Hydrauliköl, Schweißdraht
- [ ] Ersatzteile: Leuchtstoffröhren, Motoren, Lüftermotoren, Schalter, Leitungen, Generator-Zündkerzen/-filter, Druckluftschläuche, Bohrer und Montagematerial
- [ ] Originalgegenstände und Mechaniken vor Umsetzung prüfen; keine doppelten Wagenheber, Feuerlöscher oder unnötigen Schraubenschalen; Garagenheizung zurückgestellt

### Kompatibilität und Release

- [ ] Sichere Einzelspieler-Speicherung und Migration ohne Änderung fremder Spielstanddaten prüfen
- [x] SummerSync-Anbindung für hostautoritative Montage, Strom, Bewegung, Besitz, Griffzustand und späteren Beitritt
- [ ] SummerSync mit identischen Builds im Spiel prüfen
- [ ] Regressionstests, Performance, Installationsanleitung und erster öffentlicher Release
