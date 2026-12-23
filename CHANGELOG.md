# Versions-Historie

- 2.0.1 @ 23.12.2026 15:35
  - Änderung: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ nur noch im Panel „Protokollierung und Debug“, nicht mehr im Experten-Bereich
  - interne Änderungen
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Panel „Protokollierung und Debug“ mit Modul-Informationen/Ressourcenverbrauch, verdeckte Felder mit _einblenden_, Zuordnung des WebHooks prüfbar, Datenfluss-Helfer, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch

- 2.0 @ 20.12.2026 09:30
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
  - Fix: `Notice_Log()` einer Ereignis-Instanz brach mit einem Fehler ab; das Log geht jetzt über die zugeordnete Regel
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`

- 1.18.1 @ 18.12.2026 10:17
  - Fix: Anwesenheitsstatus ließ sich bei Darstellungen (ohne Variablenprofil) nicht mehr setzen
  - update submodule CommonStubs
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)
    - Darstellungen: `DataRatePresentation()`

- 1.18 @ 17.12.2026 15:01
  - Neu: optional Darstellungen statt Variablenprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen); bei Darstellungen werden keine Variablenprofile mehr angelegt, nicht mehr benutzte lassen sich im Experten-Bereich löschen
  - Änderung: Konfigurationsformular: Panel „Protokollierung und Debug“ (Geheimnisse unmaskiert im Debug), Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile; Panel „Protokollierung“ der Mitteilungs-Basis heißt jetzt „Mitteilungsprotokoll“
  - Änderung: Variablenprofile werden erst beim Übernehmen der Konfiguration der Mitteilungs-Basis angelegt
  - Änderung: Mindestversion Symcon 8.0
  - Fix: Dokumentation (Ident _EventStarted_)
  - update submodule CommonStubs
    - Darstellungen statt Variablenprofilen
    - Formular: Panel „Protokollierung und Debug“, Modul-Informationen als Dialog und auch im Debug
    - Darstellungen: negative Werte in roter Schrift (nicht bei dBm), Wertanzeige mit Abstufung der Einheit bzw. als Dauer
    - Prüfung von Werten gegen die Profil-Definition auch ohne angelegtes Variablenprofil

- 1.17 @ 07.12.2026 11:58
  - Änderung: Geheimnisse in Parametern (z. B. Token in den Skript-Parametern eines Benutzers) werden im Debug maskiert; im Panel „Information“ lassen sie sich für eine begrenzte Zeit einblenden
  - Fix: Schreibfehler in der Dokumentation
  - update submodule CommonStubs
    - MaskSecrets(), optional unmaskierte Ausgabe im Panel „Information“
    - GetOAuthState(), CheckOAuthState(), ClearOAuthState(), UnregisterOAuth()
    - Fix UnregisterHook()

- 1.16.1 @ 29.11.2026 17:43
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
  - update submodule CommonStubs
    - Fix: _GetArrayElem()_ liefert den Default, wenn die Daten kein Array sind
    - GitHub-Action und Submodul .style entfernt

- 1.16 @ 29.11.2026 14:07
  - Neu: Unterstützung der Kachel-Visualisierung
  - Fix: NoticeEvent: die Option "Schweregrad erhöhen" war wirkungslos
  - Fix: NoticeRule: die Parameter eines Empfängers wurden immer vom ersten Empfänger der Liste genommen
  - Fix: fehlende bzw. fehlerhafte Übersetzungen von Meldungen der Konfigurationsprüfung (NoticeBase)
  - Fix: NoticeRule: Notice_TriggerRule() lieferte immer false
  - Fix: NoticeRule: "Regelgültigkeit prüfen" brach bei ungültiger Konfiguration mit einem Fehler ab
  - Fix: NoticeEvent: "Mitteilung-Details anzeigen" zeigte bei Wiederherstellung nicht die tatsächlich verwendeten Werte
  - Fix: NoticeBase: Skript-Mitteilung schlug fehl, wenn für den Benutzer keine Skript-Parameter gespeichert waren
  - Fix: NoticeBase: Prüfung der Mail-Adresse (u.a. waren "+" und "_" nicht zulässig)
  - Fix: NoticeBase: Protokoll-Ziel bei fehlgeschlagener Skript-Mitteilung, HTML der Mitteilungsliste (tbody)
  - Änderung: Versions-Historie in CHANGELOG.md ausgelagert
  - interne Änderungen

- 1.15 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 1.14 @ 28.03.2026 09:48
  - Fix: Meldung der Wiederherstellung nur, wenn eine Erstmeldung erfolgt ist (relevant z.B. wenn während einer möglichen initialen Wartezeit das auslösende Problem behoben wurde)
  - Fix: Anpassung für IPS 9
  - update submodule CommonStubs

- 1.13 @ 01.11.2024 12:16
  - Fix: fehlende Wiederherstellung-Meldung bei Event ohne definierte Wiederholung
  - update submodule CommonStubs

- 1.12 @ 29.02.2024 10:44
  - Fix: leere Liste der Mitteilunegn verursachte Fehler bei der Erzeugung der HTML-Box "Mitteilungen"
  - update submodule CommonStubs

- 1.11 @ 29.01.2024 11:16
  - Änderung: Medien-Objekte haben zur eindeutigen Identifizierung jetzt ebenfalls ein Ident
  - update submodule CommonStubs

- 1.10 @ 31.12.2023 16:15
  - Fix: unter Umständen wurde das Meldeereignis nicht deaktiviert, obwohl die Auslösebedingung nicht (mehr) erfüllt war

- 1.9 @ 03.11.2023 11:06
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 1.8 @ 04.07.2023 14:44
  - Fix: Anpassung der Spaltenbreite der Tabellen
  - Fix: Schreibfehler korrigiert
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 1.7.1 @ 11.03.2023 14:47
  - Fix: Initialisierungsfehler in der Instanz-Konfiguration, wenn es nicht genau eine NoticeBase gibt
  - Fix: Typo im README korrigiert

- 1.7 @ 19.10.2022 09:48
  - Neu: einige Standard-Aktionen zum Setzen von Variablen dupliziert und mit Logging versehen

- 1.6.2 @ 11.10.2022 08:28
  - update submodule CommonStubs

- 1.6.1 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 1.6 @ 31.08.2022 09:13
  - Verbesserung: Referenzen setzen für den Inhalt des Scriptes in "NoticeEvent"
  - update submodule CommonStubs

- 1.5.2 @ 27.08.2022 16:50
  - Fix: bessere Prüfung auf vorhandenen Event-Bedingung

- 1.5.1 @ 19.08.2022 10:57
  - Ausgabe der Benutzer war z.T. in Großschreibung
  - update submodule CommonStubs

- 1.5 @ 05.07.2022 10:00
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert
  - Übersetzung ergänzt

- 1.4.2 @ 22.06.2022 10:30
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert

- 1.4.1 @ 28.05.2022 11:37
  - update submodule CommonStubs
    Fix: Ausgabe des nächsten Timer-Zeitpunkts

- 1.4 @ 25.05.2022 16:55
  - die Modul-Aktivität steht zur vereinfachten Prüfung in einem zusätzlichen Panel zur Verfügung
  - interne Funktionen sind nun entweder private oder nur noch via IPS_RequestAction() erreichbar
  - einige Funktionen (GetFormElements, GetFormActions) waren fehlerhafterweise "protected" und nicht "private"

- 1.3.6 @ 18.05.2022 10:23
  - in Meldungsliste auch mehrzeilige Einträge darstellen

- 1.3.5 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 1.3.4 @ 10.05.2022 15:06
  - update submodule CommonStubs
  - SetLocation() -> GetConfiguratorLocation()
  - weitere Absicherung ungültiger ID's

- 1.3.3 @ 29.04.2022 15:24
  - Überlagerung von Translate und Aufteilung von locale.json in 3 translation.json (Modul, libs und CommonStubs)

- 1.3.2 @ 26.04.2022 12:22
  - Korrektur: self::$IS_DEACTIVATED wieder IS_INACTIVE

- 1.3.1 @ 24.04.2022 10:32
  - Übersetzung vervollständigt

- 1.3 @ 21.04.2022 09:27
  - Implememtierung einer Update-Logik
  - diverse interne Änderungen

- 1.2.3 @ 16.04.2022 10:25
  - Übergabe zusätzlicher Variablen an das Ereignis-Script
  - Instanz-Debug etwas ergänzt

- 1.2.2 @ 13.04.2022 15:13
  - potentieller Namenskonflikt behoben (trait CommonStubs)

- 1.2.1 @ 12.04.2022 18:05
  - Ausgabe der Instanz-Timer unter "Referenzen"
  - Steuerung der zusätzlichen Protokollierung aus dem Event-Script (siehe 'log_additionally')

- 1.2 @ 04.04.2022 11:14
  - Script des Mitteilungs-Ereignisses: Möglichkeit, die Mitteilung zusätzlich zu protokollieren (übersteuert die Einstellung in der Regel)

- 1.1.1 @ 29.03.2022 13:47
  - Korrektur zu 1.1 (WFC_PushNotification war fehlerhafterweise zu WFC_PushNotice geworden)
  - Korrektur im README.md

- 1.1 @ 28.03.2022 10:31
  - Aufgrund von Namenskonflikten: Notification -> Notice

- 1.0.8 @ 17.03.2022 17:53
  - Ausgabe der Aufruf-Historie (CallChain)

- 1.0.7 @ 03.03.2022 14:02
  - Absicherung $action.restrictions.moduleID
  - Anzeige referenzierter Statusvariablen

- 1.0.6 @ 03.03.2022 10:08
  - Fix in CommonStubs

- 1.0.5 @ 01.03.2022 21:53
  - Anzeige der Referenzen der Instanz
  - Default von 'max_repetitions' ist nun 0

- 1.0.4 @ 28.02.2022 16:18
  - Action createLogEntry gibt es in allen drei Modulen

- 1.0.3 @ 28.02.2022 10:02
  - teilweise (Webfront, Log) wird, wenn "message" nicht angegeben ist, stattdessen "subject" verwendet

- 1.0.2 @ 27.02.2022 11:27
  - LogMessages überarbeitet
  - Korrekturen

- 1.0.1 @ 26.02.2022 06:52
  - GetPresence() ist wieder public

- 1.0 @ 25.02.2022 19:32
  - initiale Version
