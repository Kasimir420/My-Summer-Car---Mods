# Pending in-game tests / Ausstehende Spieltests

## English

Status: MSC-QOL-DEV 2.2.0 — 2027-01-02. Required boat single-player acceptance is still pending separately.

All 14 required single-player checks and 42 offline checks for 2.1.1 passed. The following manual tests are deliberately deferred and do not block further development. They are not considered passed for the current build.

- [ ] **Remapped sprint control:** Verify sprint-to-stand with a custom native sprint binding. Previously passed in 2.0.3; not retested in 2.1.1.
- [ ] **Multiplayer — sprint-to-stand:** Verify both crouch heights, headroom protection and normal sprint behavior.
- [ ] **Multiplayer — white double bed:** Verify native sleep and wake, including host and guest interactions and the unchanged blue bed.
- [ ] **Multiplayer — Debug Mode and lifecycle:** Verify initialization, world/session transitions and diagnostic output without gameplay interference.
- [ ] **Multiplayer — boat:** Verify the second gear stays unavailable for host and guests, stock R/N/1 remain functional, and session changes leave no altered thrust, pitch or fuel rate.

Maintain this checklist as development progresses. Add deliberately deferred manual tests and mark them complete only after actual in-game confirmation. Planned but unimplemented features belong in ROADMAP.md. Offline checks do not replace manual acceptance.

## Deutsch

Stand: MSC-QOL-DEV 2.2.0 — 02.01.2027. Die erforderliche Einzelspieler-Abnahme des Bootes steht separat aus.

Alle 14 erforderlichen Einzelspieler-Prüfungen und 42 Offline-Prüfungen für 2.1.1 wurden bestanden. Die folgenden manuellen Tests sind bewusst zurückgestellt und blockieren die weitere Entwicklung nicht. Sie gelten für die aktuelle Version nicht als bestanden.

- [ ] **Umbelegte Sprintsteuerung:** Aufstehen mit individuell belegter nativer Sprinttaste prüfen. Bereits in 2.0.3 bestanden; in 2.1.1 nicht erneut getestet.
- [ ] **Multiplayer — Aufstehen per Sprintsteuerung:** Beide Duckhöhen, Kopffreiheitsprüfung und normales Sprintverhalten prüfen.
- [ ] **Multiplayer — weißes Doppelbett:** Natives Schlafen und Aufwachen für Host und Gäste sowie unveränderte Funktion des blauen Betts prüfen.
- [ ] **Multiplayer — Debug-Modus und Lifecycle:** Initialisierung, Welt-/Sitzungswechsel und Diagnoseausgabe ohne Beeinträchtigung der Spielmechanik prüfen.
- [ ] **Multiplayer — Boot:** Prüfen, dass der zweite Gang bei Host und Gästen gesperrt bleibt, R/N/1 unverändert funktionieren und nach Sitzungswechseln Schub, Tonhöhe und Verbrauch unverändert bleiben.

Diese Checkliste während der Entwicklung fortlaufend pflegen. Bewusst zurückgestellte manuelle Tests ergänzen und erst nach tatsächlicher Bestätigung im Spiel abhaken. Geplante, noch nicht implementierte Funktionen gehören in ROADMAP.md. Offline-Prüfungen ersetzen keine manuelle Abnahme.
