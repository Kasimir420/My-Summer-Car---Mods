# MSC Quality of Life

[Roadmap](ROADMAP.md) · [Deutsch](#deutsch)

## English

**MSC-QOL-DEV 2.0.1** is the current development build of MSC Quality of Life for My Summer Car and MSCLoader. Its current feature stands the player up when they press their configured sprint control while crouched on foot, provided there is enough headroom. It uses the game's own stance transition.

Open **MSC-QOL-DEV** in the native MSCLoader settings. Choose **English**, **Deutsch** or **Suomi** in the first field. The **Player & Controls** setting is enabled by default and can be turned off. MSCLoader saves both preferences.

The 2.0.0 single-player test confirmed the main menu, MSCLoader integration, language selection and settings. Sprint-to-stand failed because initialization looked for two player state flags outside the native Crouch state machine that owns them. 2.0.1 corrects the binding. The offline regression passed against the game data and loader interfaces. Single-player verification of sprint-to-stand remains pending. SummerSync playtesting is deferred.

See the [roadmap](ROADMAP.md#english) for planned features and compatibility work.

## Deutsch

**MSC-QOL-DEV 2.0.1** ist die aktuelle Entwicklungsfassung von MSC Quality of Life für My Summer Car und MSCLoader. Wenn du zu Fuß geduckt bist und deine konfigurierte Sprintsteuerung betätigst, richtet sich die Spielfigur bei ausreichender Kopffreiheit auf. Die Mod verwendet dafür den Aufstehvorgang des Spiels.

Öffne **MSC-QOL-DEV** in den nativen MSCLoader-Einstellungen. Im ersten Feld kannst du **English**, **Deutsch** oder **Suomi** wählen. Die Option unter **Spieler & Steuerung** ist standardmäßig aktiviert und lässt sich ausschalten. MSCLoader speichert beide Einstellungen.

Der Einzelspieler-Test von 2.0.0 bestätigte Hauptmenü, MSCLoader-Integration, Sprachauswahl und Einstellungen. Die Aufstehfunktion scheiterte beim Laden, weil zwei Spielerzustände außerhalb des nativen Duck-FSM gesucht wurden. 2.0.1 bindet beide am richtigen Ort. Die Offline-Regression mit den Spieldaten und Loader-Schnittstellen ist bestanden. Die erneute Einzelspieler-Prüfung der Aufstehfunktion steht aus. SummerSync-Spieltests sind zurückgestellt.

Geplante Funktionen und Kompatibilitätsarbeiten stehen in der [Roadmap](ROADMAP.md#deutsch).
