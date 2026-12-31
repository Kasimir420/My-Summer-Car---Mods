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
- [ ] Retest stationary reading and envelope pickup, drop, re-pick and posting in single-player. The remaining delivery chain and SummerSync playtests are pending.
- [ ] Retest the hotfix and verify the full chain in single-player. SummerSync playtests are pending.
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

Abgehakte Punkte sind implementierte Entwicklungsfunktionen, keine verÃ¶ffentlichten oder vollstÃ¤ndig validierten Funktionen. Offene Punkte sind geplant oder benÃ¶tigen weitere Tests. Die Roadmap umfasst kurz- und langfristige Vorhaben. Preise und technische Details sind vorlÃ¤ufig.

### Garage und Grubenabdeckung

- [x] Motorisierte Grubenabdeckung, farbige Stahllamellen, 4,5 Sekunden Bewegungszeit
- [x] Montierbarer Schalter, vier 8-mm-Schrauben, manuelle Verkabelung und acht Clips
- [x] Hausstrom, Sicherungskasten, Anzeigen und GerÃ¤usche; SchlieÃŸen getestet
- [x] Detaillierte Modelle fÃ¼r Schalter, Sicherungskasten und Kabel, wandnahe FÃ¼hrung und korrigierte Beschriftungen
- [x] Neuer Regalplatz und zweistufiger Griff fÃ¼r die Kabelrolle, natives Tragen, Schalter-Montage per Linksklick und sichtbares AusrÃ¼sten der Rolle
- [x] Schalter-Montage und Rollengriff in 0.10.8 im Einzelspieler bestÃ¤tigt
- [x] Zweiter Schalter in der Grube gegenÃ¼ber der Treppe mit eigener, manuell verlegbarer Kabelrolle
- [x] Manuelle NotÃ¶ffnung aus der Grube
- [x] Austauschbare Kabelrollen, feste Zuleitung zur Grube und HindernisprÃ¼fung im Fahrweg
- [x] Austauschbare Schalter, Verkabelung vor der Montage und lokaler Kopfschutz
- [x] Grubenkollision und Duckstufen mit 0.11.2 im Einzelspieler bestÃ¤tigt
- [x] StromunabhÃ¤ngige NotÃ¶ffnung, ausgerichtete Kabelschellen und bÃ¼ndige BodendurchfÃ¼hrung in 0.11.3 umgesetzt
- [x] EPC9-Migration mit Sicherungen auÃŸerhalb verwalteter Welten offline geprÃ¼ft
- [x] TatsÃ¤chliche Motorlaufzeit und vom Host vorgegebene Fahrzeit in 0.11.4 offline geprÃ¼ft
- [x] SortierunabhÃ¤ngige EPC10-DatensÃ¤tze und Migration offline geprÃ¼ft
- [x] Englische und deutsche native Einstellungen, Aufstehen per Sprinttaste und korrigierte Kabelhalterungen implementiert
- [x] Englische Standardsprache, deutsche Ãœbersetzung und Kategorien mit 0.11.4 im Spiel bestÃ¤tigt
- [x] Ãœberarbeitete Kabelgeometrie und acht getrennte Verlegeziele je Trasse mit 0.11.5 offline geprÃ¼ft
- [x] EPC10-Weltzuordnung sowie fertige Anlagen und Teilmontage in neu gestarteten Testprozessen geprÃ¼ft
- [x] Wellrohr, kleine Befestigungsschrauben und zusÃ¤tzliche Schelle am Garagenschalter umgesetzt
- [x] Garagenaufbau bei geschÃ¼tzten Montagedaten offline gegen 0.11.6 und 0.11.7 geprÃ¼ft
- [x] Dreiecksspitzen der Kabelschellen in den verwalteten Mesh-Puffern reproduziert und korrigiert
- [x] Korrigierte Kabelgeometrie und -optik mit 0.11.8 im Spiel bestÃ¤tigt
- [x] Wandanschluss, rechte Kabelschelle und Distanz-Meshes mit 0.11.9 offline geprÃ¼ft
- [x] Versetzte Schalterbaugruppen, einfache Kabelgeometrie und weniger Renderer mit 0.11.10 offline geprÃ¼ft
- [x] Beide Schalterpositionen und verbesserte Performance mit 0.11.10 im Spiel bestÃ¤tigt
- [x] Verifizierte Weltzuordnung Ã¼ber Prozessneustarts und fehlgeschlagene atomare SchreibvorgÃ¤nge mit 0.11.11 offline geprÃ¼ft
- [x] Einzelspieler-Weltkennung Ã¼ber MSCLoader, Altsicherung und wiederholte Prozessneustarts mit 0.11.12 offline geprÃ¼ft
- [x] Speicherung der vollstÃ¤ndig montierten Grubenabdeckung mit 0.11.12 im Spiel bestÃ¤tigt
- [ ] VollstÃ¤ndigen Speicherzyklus und Neustart mit optionalen Save Manager 0.1.13-Profilen im Spiel prÃ¼fen
- [ ] SummerSync in einer spÃ¤teren Testphase im Spiel prÃ¼fen
- [ ] Fahrzeugbelastung, Hinderniserkennung, Ã–ffnungssicherheit und Speicherung prÃ¼fen
- [ ] Elektrisches Dachfenster
- [ ] Elektrisches Garagentor, Werkstattbeleuchtung und LÃ¼ftung

### Boot

- [x] Zweiten VorwÃ¤rtsgang am nativen Schalthebel, Abschaltpfad und zweisprachige Einstellungen mit 0.12.0 offline geprÃ¼ft
- [x] Wahl des zweiten Gangs mit 0.12.0 im Spiel bestÃ¤tigt
- [x] Neuladen der Aktionen beim Motorstart offline reproduziert und Schubanbindung mit 0.12.1 korrigiert
- [x] Grundfunktion des Boots-Upgrades mit 0.12.1 im Spiel bestÃ¤tigt
- [x] HÃ¶heres Mindesttempo, AbwÃ¼rgen bei Restfahrt und einstellbaren nativen Kraftstoffverbrauch mit 0.12.2 offline geprÃ¼ft
- [x] Boots-Upgrade mit 0.12.2 im Spiel bestÃ¤tigt

### Elektrische Infrastruktur

- [x] Drei SicherungsplÃ¤tze, Statusanzeige und Host-Anbindung fÃ¼r gekaufte Teimo-Sicherungen
- [ ] Teimo-Ersatz im Spiel und Kastenzustand mit SummerSync prÃ¼fen

- [ ] Gemeinsames Stromnetz, Verbrauch, Ãœberlastung und Original-Sicherungen
- [ ] Steckdosen, Kabeltrommeln, Steckdosenleisten und Sicherungskastenerweiterung
- [ ] Notstromgenerator, Zeitschaltuhren und VerbrauchsmessgerÃ¤t
- [ ] Tragbarer Baustrahler mit getrennt wÃ¤hlbarem Akku- und R20-Batteriebetrieb; kein automatischer Wechsel
- [ ] Herausnehmbarer Akku, LadegerÃ¤t und Ersatzakkus
- [ ] Elektrische Bohrmaschine und zusÃ¤tzliche montierbare Rauchmelder

### Werkstatt und Druckluft

- [ ] Kompressor mit Tank, Manometer, automatischer NachfÃ¼llung und Stromverbrauch
- [ ] Druckluftschlauchtrommel, Schlagschrauber, ReifenfÃ¼llgerÃ¤t und Ausblaspistole
- [ ] Individueller Reifendruck, BefÃ¼llen/Ablassen, Grip, Rollwiderstand, VerschleiÃŸ und Fleetari-Integration
- [ ] Premium-Motorheber, drehbarer MotorstÃ¤nder und mobiler Werkzeugwagen
- [ ] Teilewaschbecken mit Reinigungsmitteln und Pumpe; Werkstattsauger mit Filter und Beutel
- [ ] Schraubstock und ausfahrbare verriegelbare UnterstellbÃ¶cke
- [ ] Langfristig: HebebÃ¼hne, Reifenmontiermaschine, SchweiÃŸgerÃ¤t, Deckenkran und Motordiagnosestation

### Haus und Wohnkomfort

- [x] Native Schlafinteraktion am weiÃŸen Doppelbett in 0.13.0 umgesetzt
- [x] WeiÃŸes Bett mit 0.13.0 im Einzelspieler bestÃ¤tigt
- [ ] Alle Kombinationen mit dem blauen Bett in SummerSync prÃ¼fen

- [ ] Kaffeemaschine, Mikrowelle, Wasserkocher, digitaler Wecker und Tischventilator
- [ ] Elektrische RolllÃ¤den, Gefriertruhe, GeschirrspÃ¼ler und GaragenkÃ¼hlschrank
- [ ] Anrufbeantworter fÃ¼r verpasste NPC-Anrufe
- [ ] Langfristig analoge Ãœberwachungskameras

### Garten und GrundstÃ¼ck

- [ ] GroÃŸe Grillstation mit Original-Grillkohle
- [ ] Hochdruckreiniger, Gartenschlauchtrommel, Wasserpumpe und Gartenregner
- [ ] Einfahrtbeleuchtung, elektrisches GrundstÃ¼ckstor und Wetterstation
- [ ] Gartenhaus-, Carport- und GartenmÃ¶bel-BausÃ¤tze mit manueller Montage und Bohrmaschine

### Wirtschaft, Wartung und gemeinsame Systeme

- [x] KOTI & KORJAAMO: physisches 3D-Design und interaktiver Browserprototyp abgenommen (73 geplante Produkte, fÃ¼nf Kategorien; nur Design)
- [x] 0.14.0: physischer Katalog und zweisprachige interaktive Leseansicht
- [x] Weltbezogene Speicherung, exklusiver Lesezugriff und gemeinsame Auswahl fÃ¼r SummerSync implementiert
- [x] 0.14.1: fehlenden Katalog aus dem ersten Spieltest mit 0.14.0 korrigiert. Wheel ignorierte den Parts-Kollisionslayer des Tisches.
- [x] 0.14.1 im Einzelspieler bestÃ¤tigt: Tischposition, geschlossenes Modell, Aufheben, Ablegen, Leseansicht und BlÃ¤ttern.
- [x] 0.14.2 implementiert Ã–ffnen, SchlieÃŸen und UmblÃ¤ttern am Modell und behebt den gemeinsamen ESC-Tastendruck.
- [x] Einzelspieler-Feedback zu 0.14.2 bestÃ¤tigt die getesteten Katalogfunktionen und den ESC-Hotfix.
- [x] 0.14.3 implementiert einen festen Rahmen in der Vollbildansicht und vollstÃ¤ndiges beidseitiges UmblÃ¤ttern.
- [x] Fester Rahmen und vollstÃ¤ndiges UmblÃ¤ttern mit 0.14.3 im Einzelspieler abgenommen.
- [x] 0.14.4 ergÃ¤nzt 650 ms UmblÃ¤tterdauer, feine Papierkanten und dezente Schatten.
- [x] 0.14.4 im Einzelspieler abgenommen. Katalogphase 3 ist im Einzelspieler abgeschlossen.
- [ ] Weitere Spieltests fÃ¼r Speicherung, Inventare und SummerSync.
- [x] Native Mechaniken fÃ¼r Phase 4 offline untersucht.
- [x] Einzelauswahl an der Kasse, DEV-Verpackung und Preisbindung freigegeben.
- [x] 0.15.0 implementiert die Bestell-, Bezahl- und Lieferkette fÃ¼r den DEV-Artikel.
- [x] Einzelspieler-Test mit 0.15.0 bestÃ¤tigt DEV-Mengen, Preise und Speicherung. Aufnahme, AusrÃ¼sten und Umschlagplatzierung schlugen im Test fehl.
- [x] Im Einzelspieler mit 0.15.1 wurden Auswahl, Preise, Speicherung und Umschlagerstellung bestÃ¤tigt. Die fehlerhafte Aufnahme blockierte den Test der Lieferkette.
- [x] 0.15.2 bindet lokale UmschlÃ¤ge an die native Aufnahme und fixiert den Katalog auf dem Wohnzimmertisch. Alte Auswahlen werden Ã¼bernommen.
- [x] Im Einzelspieler-Test mit 0.15.2 war der Katalog unsichtbar. 0.15.3 trennt das sichtbare Modell vom Lesecollider auf dem ausgeblendeten Layer.
- [ ] StationÃ¤res Lesen sowie Aufnehmen, Ablegen, erneutes Aufnehmen und Einwerfen im Einzelspieler erneut prÃ¼fen. Weitere Lieferkette und SummerSync-Spieltests stehen aus.
- [ ] Hotfix und vollstÃ¤ndige Kette im Einzelspieler testen. SummerSync-Spieltests stehen aus.
- [ ] Bestellungen, Bezahlung, Lieferungen und ausgewogene Preise in Finnmark
- [ ] Einzelne Produkte entwickeln und ergÃ¤nzen; unfertige Produkte bleiben wÃ¤hrend der Entwicklung Platzhalter
- [ ] ZurÃ¼ckgestellt: stationÃ¤ren Originalkatalog in der Garage bei unverÃ¤ndertem Bestellsystem Ã¼berarbeiten
- [ ] ZurÃ¼ckgestellt: Inventar-Mod-KompatibilitÃ¤t bestehender Kabelrollen und Schalter verbessern
- [ ] Gemeinsame Schmutz-, Staub-, Ã–l-, Reinigungs- und Wassersimulation
- [ ] GerÃ¤teverschleiÃŸ, Reparaturen, Energiespeicher und Montagesystem
- [ ] Verbrauchsmaterial: Teilereiniger, Entfetter, Staubsaugerfilter/-beutel, Kompressor- und HydraulikÃ¶l, SchweiÃŸdraht
- [ ] Ersatzteile: LeuchtstoffrÃ¶hren, Motoren, LÃ¼ftermotoren, Schalter, Leitungen, Generator-ZÃ¼ndkerzen/-filter, DruckluftschlÃ¤uche, Bohrer und Montagematerial
- [ ] OriginalgegenstÃ¤nde und Mechaniken vor Umsetzung prÃ¼fen; keine doppelten Wagenheber, FeuerlÃ¶scher oder unnÃ¶tigen Schraubenschalen; Garagenheizung zurÃ¼ckgestellt

### KompatibilitÃ¤t und Release

- [ ] Sichere Einzelspieler-Speicherung und Migration ohne Ã„nderung fremder Spielstanddaten prÃ¼fen
- [x] SummerSync-Anbindung fÃ¼r hostautoritative Montage, Strom, Bewegung, Besitz, Griffzustand und spÃ¤teren Beitritt
- [ ] SummerSync mit identischen Builds im Spiel prÃ¼fen
- [ ] Regressionstests, Performance, Installationsanleitung und erster Ã¶ffentlicher Release
