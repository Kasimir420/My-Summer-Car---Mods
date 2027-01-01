# MSC Quality of Life

[Roadmap](ROADMAP.md) · [Deutsch](#deutsch)

## English

**MSC-QOL-DEV 2.0.3** is the current development build of MSC Quality of Life for My Summer Car and MSCLoader. Its current feature stands the player up when they press their configured sprint control while crouched on foot, provided there is enough headroom. It uses the game's own stance transition.

Open **MSC-QOL-DEV** in the native MSCLoader settings. Choose **English**, **Deutsch** or **Suomi** in the first field. The **Player & Controls** setting is enabled by default and can be turned off. MSCLoader saves both preferences.

The 2.0.2 playtest detected native sprint input in both crouch positions. The headroom check falsely treated floor contacts at the lower player pivot as obstructions. Version 2.0.3 starts the probe from the first-person eye height, aligned with the controller, and checks through to the standing height. The opt-in diagnostic remains available. The fix needs in-game verification. The intermittent missing PostLoad callback remains under investigation. SummerSync playtesting is deferred.

See the [roadmap](ROADMAP.md#english) for planned features and compatibility work.

## Deutsch

**MSC-QOL-DEV 2.0.3** ist die aktuelle Entwicklungsfassung von MSC Quality of Life für My Summer Car und MSCLoader. Wenn du zu Fuß geduckt bist und deine konfigurierte Sprintsteuerung betätigst, richtet sich die Spielfigur bei ausreichender Kopffreiheit auf. Die Mod verwendet dafür den Aufstehvorgang des Spiels.

Öffne **MSC-QOL-DEV** in den nativen MSCLoader-Einstellungen. Im ersten Feld kannst du **English**, **Deutsch** oder **Suomi** wählen. Die Option unter **Spieler & Steuerung** ist standardmäßig aktiviert und lässt sich ausschalten. MSCLoader speichert beide Einstellungen.

Der Spieltest von 2.0.2 bestätigte die native Sprinterkennung in beiden Duckhöhen. Die Kopffreiheitsprüfung wertete Bodenkontakte am unteren Spieler-Pivot fälschlich als Hindernisse. Version 2.0.3 prüft von der Ego-Augenhöhe entlang der Mitte des Controllers bis zur Stehhöhe. Die zuschaltbare Diagnose bleibt verfügbar. Die Korrektur muss im Spiel geprüft werden. Der sporadisch fehlende PostLoad-Aufruf bleibt ungeklärt. SummerSync-Spieltests sind zurückgestellt.

Geplante Funktionen und Kompatibilitätsarbeiten stehen in der [Roadmap](ROADMAP.md#deutsch).
