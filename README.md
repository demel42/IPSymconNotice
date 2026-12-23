# IPSymconNotice

[![IPS-Version](https://img.shields.io/badge/Symcon_Version-8.2+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Code](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)
7. [Versions-Historie](#7-versions-historie)

## 1. Funktionsumfang

In dem Modul geht es darum, Mitteilungen von Benutzern in Abhängigkeit von den Anwesenheit der Benutzer zu steuern.

Es werden 5 Wege der Mitteilung unterstützt
- Push-Nachricht via WebFront<br>
setzt ein oder mehrere Webfront-Instanzen voraus, die mit Endgeräten gekoppelt sind
- Push-Nachricht via Kachel-Visualisierung<br>
setzt ein oder mehrere Instanzen der Kachel-Visualisierung voraus, die mit Endgeräten gekoppelt sind (ab IP-Symcon 7.0)
- E-Mail<br>
setzt ein eingerichtetes Symcon-Modul **SMTP** voraus
- SMS<br>
setzt entweder das Symcon-Modul **SMS REST** (Clickatell) voraus oder das Modul **Sipgate Basic**
- Skript<br>
ein beliebiges Script um die Anbindung sonstiger Mitteilungswege / Dienste zu ermögliche. (_Pushover_, _Pushsafer_ etc).


Es werden 5 Schweregrade unterstützt:

| Bezeichnung | Ident  | Wert |
| :---------- | :----- | :--- |
| Information | info   | 1 |
| Hinweis     | notice | 2 |
| Warnung     | warn   | 3 |
| Alarm       | alert  | 4 |
| Fehlersuche | debug  | 5 |

Die Idee ist dabei, das Mitteilungen in Gruppen zusammengefasst werden, die den gleichen Empfängerkreis haben.

Hierzu gibt es drei Module:

### Mitteilungs-Basis (_NoticeBase_)
Hier werden grundsätzlich Einstellungen gemacht, unter anderem die _Benutzer_ mit deren Kommunikationswegen angelegt.
Zu jedem Benutzer wird eine Variable angelegt, die den Anwesenheitsstatus repräsentiert. Da es ja ganz unterschiedliche Wege gibt, wie Anwesenheiten ermittelt werden,
wird das von dem Modul nicht selbst ermittelt sondern die Ermittlung (z.B. mittels _Geofency_) muss über ein Ereignis in die entsprechenden Variablen der Mitteilungs-Basis
übertragen werden; hierfür gibt es eine passende _RequestAction_.

Es gibt die Präsezstatus:

| Status      | Wert |
| :---------- | :--- |
| zu Hause    | 1 |
| unterwegs   | 2 |
| im Urlaub   | 3 |

Zu den personenbezogenen Präsenz-Status-Variablen (Variable *PresenceState_\<Benutzerkürzel\>*) gibt es noch drei Variablen
- _alle abwesend_ (Variable _AllAbsent_)<br>
keine der Personen ist mehr zu Hause, ann als Trigger benutz werden um z.B. zu überprüfen, ob alle Fenster zu sind etc
- _zuletzt gegangen_ (Variable _LastGone_)<br>
Person, die als letzt das Haus verlassen hat, danach ist das Haus "leer"
- _zuerst gekommen_ (Variable _FirstCome_)<br>
die Person, die als erste das leere Haus betreten hat

Neben der Mitteilung wird auch eine "normale" Protokollierung unterstützt.

### Mitteilungs-Regeln (_NoticeRule_)
Hier werden die enwünschen Empfänger (Kombination von Benutzer und Kommunikationsweg) sowie die dazugehörige Bedingung definiert.

Bedingungen gibt es folgende

| Bezeichnung                 | Bedeutung |
| :-------------------------- | :-------- |
| immer                       | der eingetragenen Empfänger wird bedingungslos angesprochen |
| wenn zu Haus                | der Empfänger wird genutzt, wenn er im Status "zu Hause" ist |
| wenn unterwegs              | der Empfänger wird genutzt, wenn er im Status "unterwegs" ist.<br>Hinweis: hier zählt _im Urlaub_ nicht mit |
| erster Anwesender der Liste | erste Person auf der Liste, die zu Hause ist |
| letzter gegangen            | wenn der definierte Benutzer die Person ist, die zuletzt das Haus verlassen hat |
| erster gekommen             | wenn der definierte Benutzer die Person ist, die zuerst in das leere Haus gekommen ist |
| wenn sonst keiner           | Ersatzwert, wenn keine der sonstigen Bedingungen zutrifft |

Die Liste der Bedingungen wird der Reihefolge nach abgearbeitet, was insbesondere für _erster Anwesender der Liste_ und _wenn sonst keiner_ relevant ist.

Eine Mitteilungsregel ist immer mit einer Mitteilungs-Basis verknüpft; gibt es nur eine Mitteilungs-Basis kann die Angabe entfallen, da die Regel sich dann die
erste Instanz sucht.

### Mitteilungs-Ereignis (_NoticeEvent_)
Hiermit können Mitteilungs-Regeln verzögert bzw. wiederholt aufgerufen werden.<br>
Neben der Timerfunktion können auch Bedingungen angegeben werden, die gültig sein müssen, damit das Ereignis anläuft bzw. weiterläuft (die Bedingungen werden
bei jeder Meldung, egal ob nach Start-Verzögerung oder Wiederholung neu geprüft).

Aufgerufen wird das Mitteilungs-Ereignis i.d.R. durch IPS-Ereignisse, i.d.R. vermutlich _Ausgelöst_ oder _Zyklisch_, aber auch natürlich durch allen anderen Möglichkeiten (Ablaufplan, Skript).<br>
Wichtig ist dabei zu beachten, das die optionalen _Bedingungen_ innerhalb des Mitteilungs-Ereignis dazu dienen, zu entscheiden, ob es sich um einen zu meldenden Vorfall handelt oder ggfs. um eine Wiederherstellung (sofern man auch diese Meldung Wert legt).<br>
<br>
Bespiel: Überwachung der Stromversorgung eines wichtigen Geräts.
- die Mitteilungs-Ereignis prüft in den Bedingungen, ob die Variable (der Spannungsversorgung) auf "AUS" steht - d.h. "AUS" ist der Vorfall, "EIN" ist die Wiederherstellung.
- das "ausgelöste Ereignis" prüft auf Änderung der Variable, d..h das Mitteilungs-Ereignis wird bei dem Wechsel auf "AUS" und auf "EIN" ausgelöst und kann somit eine Wiederherstellung erkennen und melden.
<br>

Gemäß den angegebenen Einstellungen wird eine entsprechende Mitteilungs-Regel aufgerufen, dabei können durch vielfältige Einstellungen Nachrichtentext, Betreff und Schwergrad angepasst werden.

Ein laufendes Ereignis wird standardmässig durch erneuten Aufruf nicht wieder ausgelöst (siehe _TriggerEvent_).


## 2. Voraussetzungen

- Symcon ab Version 8.2

Hinweis: Die Statusvariablen werden ausschließlich vom Modul beschrieben; ein `SetValue()` aus eigenen Skripten auf diese Variablen ist nicht möglich (ab Version 2.0).

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff
*Mitteilungen* ( *Notices* ) zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL `https://github.com/demel42/IPSymconNotice` installiert werden.

### b. Einrichtung in IPS

Nun _Instanz hinzufügen_ anwählen und als Hersteller _(sonstiges)_ sowie als Gerät _Notice Base_ auswählen.
Für jede Regel muss eine Instanz vom Typ _Notice Rule_ angelegt werden und bei Bedarf _Notice Event_-Instanzen.

## 4. Funktionsreferenz

### Mitteilungs-Basis (_NoticeBase_)
`boolean Notice_Log(integer $InstanzID, string $Message, mixed $Severity, array $Params)`<br>
Erzeugt einen Eintrag in dem Protokoll vom _NoticeBase_.<br>
_Severity_ kann als numerischer Wert oder als Abkürzung übergeben werden (siehe oben).<br>
Der Aufruf kann in einem Script erfolgen, für Ablaufpläne etc gib es eine entsprechende _Aktion_.

### Mitteilungs-Regeln (_NoticeRule_)
`boolean Notice_TriggerRule(integer $InstanzID, string $Message, string $Subject, mixed $Severity, array $Params)`<br>
Löst die Mitteilungsregel aus und gemäß der Definition die Mitteilungen.<br>
_Severity_ kann als numerischer Wert oder als Abkürzung übergeben werden (siehe oben).<br>
Der Aufruf kann in einem Script erfolgen, für Ablaufpläne etc gibt es eine entsprechende _Aktion_.

`boolean Notice_Log(integer $InstanzID, string $Message, mixed $Severity, array $Params)`<br>
Ruft die korrespondierende Funktion der _NoticeBase_, dient nur zur Vereinfachung

### Mitteilungs-Ereignis (_NoticeEvent_)
`int Notice_TriggerEvent(integer $InstanzID, boolean $Force)`
Es wird das Mitteilungs-Ereignis ausgelöst (sofern die Bedingungen stimmen).
Wenn _Force_ auf _true_ steht, wird ein ggfs. laufender Ereignis neu gestartet.<br>
Der Aufruf kann in einem Script erfolgen, für Ablaufpläne etc gib es eine entsprechende _Aktion_.

`int Notice_StopEvent(integer $InstanzID)`
Es wird ein ggfs. laufendes Mitteilungs-Ereignis  gestoppt.<br>
Der Aufruf kann in einem Script erfolgen, für Ablaufpläne etc gib es eine entsprechende _Aktion_.

`boolean Notice_Log(integer $InstanzID, string $Message, mixed $Severity, array $Params)`<br>
Ruft die korrespondierende Funktion der _NoticeBase_, dient nur zur Vereinfachung.


Die den Funktionen übergebenen Parameter (_Message_, _Subject_, _Severity_, _Params_) werden mit den entsprechenden
Voreinstellung in den Instanzen ergänzt entsprechend der Hierarchie.
Diese Funktionen sind auch als Aktionen verfügbar.

Zusätzlich gibt es einige Standard-Funktionen, die um die Möglichkeit des Logging erweitert wurden.<br>

- _Schalte auf Wert mit Protokoll_<br>
Ein Duplikat der Standard-Aktionen _Schalte auf Wert_ für alle Datentypen von Variablen mit und ohne Assoziationen

- _Schalte auf Wert einer anderen Variablen mit Protokoll_<br>
Ein Duplikat der Standard-Aktion _Schalte auf Wert einer anderen Variablen_

Alle diese Aktionen haben folgende Zusatzfunktion
- man kann die _Mitteilungs-Basis_ angeben, zu der das Log geschickt werden soll; ist diese nicht angegeben, wird ein _IPS_LogMessage()_ aufgerufen
- man kann den Text für eine gelungenen bzw fehlgeschlagenen Aktion definieren, hierbei stehen Variablen zur Verfügung
  - _NAME_
    Name der Ziel-Variablen
  - _LOCATION_
    Location der Ziel-Variablen
  - _LOCATION0_, _LOCATION1_, _LOCATION2_ ...
    die in Einzelteile zerlegte Location der Ziel-Variablen, dabei ist _LOCATION0_ die Variable, _LOCATION1_ der Parent usw.
  - _VALUE_
    der zu setzenden Wert, nach Möglichkeit formatiert gemäß der Vorgabe der Ziel-Variablen

## 5. Konfiguration

### Eigenschaften

#### Mitteilungs-Basis (_NoticeBase_)

| Eigenschaft                           | Typ     | Standardwert | Beschreibung |
| :------------------------------------ | :------ | :----------- | :----------- |
| Instanz deaktivieren                  | boolean | false        | Instanz temporär deaktivieren |
|                                       |         |              | |
| Basiskonfiguration / Webfront         |         |              | |
|   Standardwert für Signaltöne         | string  |              | Töne des Webfront |
|   sonstige Standardeinstellungen      | string  |              | json-kodierte Attribute (siehe _Params_) |
|                                       |         |              | |
| Basiskonfiguration / Kachel-Visualisierung |    |              | |
|   Standardwert für Signaltöne         | string  |              | Töne der Kachel-Visualisierung |
|   sonstige Standardeinstellungen      | string  |              | json-kodierte Attribute (siehe _Params_) |
|                                       |         |              | |
| Basiskonfiguration / E-Mail           |         |              | |
|   SMTP-Instanz                        | integer | 0            | Instanz des Moduls **SMTP** |
|   sonstige Standardeinstellungen      | string  |              | json-kodierte Attribute (siehe _Params_) |
|                                       |         |              | |
| Basiskonfiguration / SMS              |         |              | |
|   SMS-Instanz                         | integer | 0            | Instanz des Moduls **SMS REST** oder **Sipgate Basic** |
|   sonstige Standardeinstellungen      | string  |              | json-kodierte Attribute (siehe _Params_) |
|                                       |         |              | |
| Basiskonfiguration / Skript           |         |              | |
|   Skript                              | integer | 0            | ID des Skriptes |
|   Standardwert für Signalisierungen   | string  |              | Kodierung von Signalisierungen |
|   sonstige Standardeinstellungen      | string  |              | json-kodierte Attribute (siehe _Params_) |
|                                       |         |              | |
| Benutzer                              |         |              | |
|   Kürzel                              | string  |              | interne Bezeichnung **nicht ändern** |
|   Bezeichnung                         | string  |              | |
|   Webfront                            | integer | 0            | ID der Webfront-Instanz |
|   Kachel-Visualisierung               | integer | 0            | ID der Instanz der Kachel-Visualisierung |
|   Mail-Adresse                        | string  |              | Mail-Adresse |
|   SMS Telefonnummer                   | string  |              | Telefonnummer für SMS |
|   Skript-Parameter                    | string  |              | json-kodierte Attribute (siehe _Params_) |
|   inaktiv                             | boolean | false        | Eintrag ist inaktiv und wird nicht beachtet |
|   unbeweglich                         | boolean | false        | Eintrag wird bei der Ermittlung der Anwesenheit nicht beachtet |
|                                       |         |              | |
| Mitteilungsprotokoll                  |         |              | |
|   Skript                              | integer | 0            | Skript zu alternativen Protokollierung |
|   Alter                               | integer | 90           | Lösch-Alter von Log-Einträgen |
|   Darstellung ...                     |         |              | Angaben zur Darstellung des Logs in der HTML-Box |
|                                       |         |              | |
| Meldungen zu Instanz-Aktivitäten      | integer |              | IPS-Meldungen zu Aktivitäten der Instanz |
|                                       |         |              | |
| Darstellungen statt Variablenprofilen verwenden | boolean | _[1]_ | ab Symcon 9.0 _[1]_ |
|                                       |         |              | |
| Protokollierung und Debug             |         |              | Panel: _Geheimnisse im Debug anzeigen_ (siehe _Geheimnisse im Debug_), Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ |

* unbeweglich<br>
z.B. für die Mitteilung an einen Admin-Mail-Account

* Basiskonfiguration / Webfront<br>
Es gibt folgende spezielle Logik:
- ein in dem Argument _Params_ der Funktion _Notice_TriggerRule_ übergebener bzw. aus den Standardeinstellungen gewonnener Eintrag _TargetID_ wird *WFC_PushNotification* übergeben.
- ist _Message_ leer und _Subject_ angegeben, wird _Subject_ in _Message_ übertragen und _Subject_ wird geleert - Grund: *WFC_PushNotification* erwartet _Message_, _Subject_ ist optional
- _Subject_ wird auf 32 Zeichen gekürzt (Vorgabe von *WFC_PushNotification*)

* Basiskonfiguration / Kachel-Visualisierung<br>
Es gibt folgende spezielle Logik:
- ein in dem Argument _Params_ der Funktion _Notice_TriggerRule_ übergebener bzw. aus den Standardeinstellungen gewonnener Eintrag _TargetID_ wird *VISU_PostNotificationEx* übergeben; das Objekt muss in der jeweiligen Kachel-Visualisierung verfügbar sein. Ohne Angabe wird _1_ (= kein Objekt) verwendet.<br>
Da Webfront und Kachel-Visualisierung in der Regel unterschiedliche Objekte enthalten, sollte _TargetID_ nicht global, sondern in den _Params_ des jeweiligen Empfängers der _NoticeRule_ angegeben werden.
- ist _Message_ leer und _Subject_ angegeben, wird _Subject_ in _Message_ übertragen und _Subject_ wird geleert
- _Subject_ wird auf 32 Zeichen, _Message_ auf 256 Zeichen gekürzt (Vorgabe von *VISU_PostNotificationEx*)

* Basiskonfiguration / SMS<br>
Es gibt folgende spezielle Logik:
- ist _Message_ nicht angegeben, wird _Subject_ verwendet (es gibt bei SMS kein getrennten Betreff)

* Basiskonfiguration / Skript<br>
alle Argumente werden über *_IPS* weitergegeben

  * die in dem Argument _Params_ den Funktionen übergebenen bzw. aus den Standardeinstellungen gewonnener Einträge

  * zusätzlich bei dem Aufruf aus _NoticeRule_

    | Ident              | Typ     | Bedeutung |
    | :----------------- | :------ | :-------- |
    | ruleID             | integer | ID der aufgerufenen _NoticeRule_ |
    | message            | string  | Nachrichten-Text |
    | subject            | string  | Betreff |
    | severity           | integer | Schweregrad |
    | signal             | string  | Signalisierung (Skript) |
    | sound              | string  | Signaltöne (Webfront, Kachel-Visualisierung) |

  * zusätzlich bei dem Aufruf aus _NoticeEvent_

    | Ident              | Typ     | Bedeutung |
    | :----------------- | :------ | :-------- |
    | eventID            | integer | ID des auslösenden _NoticeEvent_ |
    | repetition         | integer | Wiederholung |
    | recovery           | boolean | handelt sich um eine Wiederherstellungs-Mitteilung |
    | started            | integer | Auslöse-Zeitpunkt |

* Mitteilungsprotokoll / Skript<br>
alle Argumente werden über *_IPS* weitergegeben

  * die in dem Argument _Params_ der Funktion _Notice_Log_ übergebenen bzw. aus den Standardeinstellungen gewonnener Einträge

  * zusätzlich

    | Ident              | Typ     | Bedeutung |
    | :----------------- | :------ | :-------- |
    | message            | string  | Nachrichten-Text |
    | severity           | integer | Schweregrad |

#### Mitteilungs-Regeln (_NoticeRule_)

| Eigenschaft                           | Typ     | Standardwert | Beschreibung |
| :------------------------------------ | :------ | :----------- | :----------- |
| Instanz deaktivieren                  | boolean | false        | Instanz temporär deaktivieren |
|                                       |         |              | |
| Mitteilungs-Basis                     | integer | 0            | Instanz der zugehörigen Basis, nur erforderlich, wenn man mehr als eine Basis nutzen möchte  |
|                                       |         |              | |
| Standardwerte                         |         |              | |
|   Schweregrad                         | integer |              | Stardard-Schweregrad |
|   Betreff                             | string  |              | Standard-Betreff eine Mitteilung (nur _E-Mail_, _Script_) |
|   Nachricht                           | string  |              | Standard-Nachrichten-Text |
|                                       |         |              | |
|   Webfront                            |         |              | |
|     Standardwert für Signaltöne       | string  |              | Töne des Webfront |
|                                       |         |              | |
|   Kachel-Visualisierung               |         |              | |
|     Standardwert für Signaltöne       | string  |              | Töne der Kachel-Visualisierung |
|                                       |         |              | |
|   Skript                              |         |              | |
|     Standardwert für Signalisierungen | string  |              | Kodierung von Signalisierungen |
|                                       |         |              | |
| Mitteilungen protokollieren           | boolean | false        | ermöglicht, das Mitteilungen aus mit im enthaltenen automatisch auch mit dem entsprechendem Schweregrad protokolliert werden.<br>|
|                                       |         |              | |
| Empfänger                             |         |              | |
|                                       |         |              | |
| Meldungen zu Instanz-Aktivitäten      | integer |              | IPS-Meldungen zu Aktivitäten der Instanz |
|                                       |         |              | |
| Protokollierung und Debug             |         |              | Panel: _Geheimnisse im Debug anzeigen_ (siehe _Geheimnisse im Debug_), Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ |

#### Mitteilungs-Ereignis (_NoticeEvent_)

| Eigenschaft                           | Typ     | Standardwert | Beschreibung |
| :------------------------------------ | :------ | :----------- | :----------- |
| Instanz deaktivieren                  | boolean | false        | Instanz temporär deaktivieren |
|                                       |         |              | |
| Bedingungen                           | string  |              | Bedingung, wann das Ereignis gültig ist |
|                                       |         |              | |
| Mitteilungs-Details                   |         |              | |
|   Mitteilungs-Regel                   | integer |              | zu verwendende Mitteilungs-Regel |
|                                       |         |              | |
|   Betreff                             | string  |              | vorgegebener Betreff eine Mitteilung (nur _E-Mail_, _Script_) |
|   Nachricht                           | string  |              | vorgegebener Nachrichten-Text |
|   Schweregrad                         | integer |              | vorgegebener Schweregrad |
|   ... erhöhen                         | boolean | false        | Schweregrad bei jeder Widerholung erhöhen |
|                                       |         |              | |
|   Skript ...                          | string  |              | optionale Skript zur Erzeugung von individuellen Meldungstexten |
|                                       |         |              | |
| Start-Verzögerung                     |         |              | |
|   Zeiteinheit                         | integer |              | Einheit der angegebenen oder aus der Variable ausgelwsenen Zeitangabe |
|   fester Wert                         | integer |              | |
|   Variable                            | integer |              | |
|                                       |         |              | |
| Wiederholungen                        |         |              | |
|   Zeiteinheit                         | integer |              | Einheit der angegebenen oder aus der Variable ausgelwsenen Zeitangabe |
|   fester Wert                         | integer |              | |
|   Variable                            | integer |              | |
|   maximale Wiederholungen             | integer | -1           | Anzahl Meldungs-Wiederholung (-1=ohne Begrenzung, 0=einmalige Meldung) |
|                                       |         |              | |
| Wiederherstellung                     |         |              | |
|   Mitteilung ...                      | boolean | false        | nach minimal einer erfolgten Meldung kann die Wiederherstellung kommuniziert werden |
|   Betreff                             | string  |              | alternativer Betreff einer Mitteilung (nur _E-Mail_, _Script_) |
|   Nachricht                           | string  |              | alternativer Nachrichten-Text |
|   Schweregrad                         | integer |              | alternativer Schweregrad |
|                                       |         |              | |
| Meldungen zu Instanz-Aktivitäten      | integer |              | IPS-Meldungen zu Aktivitäten der Instanz |
|                                       |         |              | |
| Darstellungen statt Variablenprofilen verwenden | boolean | _[1]_ | ab Symcon 9.0 _[1]_ |
|                                       |         |              | |
| Protokollierung und Debug             |         |              | Panel: _Geheimnisse im Debug anzeigen_ (siehe _Geheimnisse im Debug_), Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ |

* Skript ...<br>
dem Skript werden in dem Array *_IPS* folgende Daten übergeben

  | Ident              | Typ     | Bedeutung |
  | :----------------- | :------ | :-------- |
  | recovery           | boolean | handelt sich um eine Wiederherstellungs-Mitteilung |
  | repetition         | integer | Wiederholung |
  | ruleID             | integer | ID der Mitteilungs-Regel |
  | severity           | integer | Schweregrad |
  | started            | integer | Auslöse-Zeitpunkt |
  | instanceID         | integer | ID des Mitteilungs-Ereignisses |
  |                    |         | falls in den Systemvariablen gesetzt ... |
  | VARIABLE           | integer | siehe [Symcon-Dokumentation](https://www.symcon.de/service/dokumentation/konzepte/automationen/php-skripte/systemvariablen/#Variable) |
  | VALUE              | string  | siehe [Symcon-Dokumentation](https://www.symcon.de/service/dokumentation/konzepte/automationen/php-skripte/systemvariablen/#Variable) |
  | OLDVALUE           | string  | siehe [Symcon-Dokumentation](https://www.symcon.de/service/dokumentation/konzepte/automationen/php-skripte/systemvariablen/#Variable) |

  Zurückgegeben wird entweder ein json-kodiertes Array mit den optionalen Argumenten

  | Ident              | Typ     | Bedeutung |
  | :----------------- | :------ | :-------- |
  | message            | string  | Nachrichten-Text |
  | ruleID             | integer | ID der Mitteilungs-Regel |
  | severity           | integer | Schweregrad |
  | summary            | string  | Betreff |
  | log_additionally   | boolean | Mitteilung zusätzlich protokollieren |

  oder ein String, der als _message_ verwendet wird. Die werte überschreiben dann eventuelle Voreinstellungen.

Beispiele:

  einfach
  ```
  echo 'Status der USV: ' . GetValueFormatted(12345);
  ```
  komplexer
  ```
  $r = [];
  if (GetValueBoolean(88888)) {
      $r['message'] = 'Wasserstand unter der Heizung erkannt';
  } else if (GetValueBoolean(77777)) {
      $r['message'] = 'Feuchtigkeit unter der Heizung erkannt';
  } else {
      if ($_IPS['recovery'])
          $r['message'] = 'Boden unter der Heizung ist wieder trocken';
      else
          $r['message'] = 'Heizung-Wassersensor OK';
      $r['severity'] = 'info';
  }
  echo json_encode($r);
  ```

_[1]_: Darstellungen statt Variablenprofilen (_Mitteilungs-Basis_, _Mitteilungs-Ereignis_)<br>
Variablen erhalten statt der Variablenprofile eine Darstellung (_Präsenz-Status_ als _Aufzählung_ mit Bedienung, _alle abwesend_ als _Wertanzeige_), ebenso die Variablen mit Standardprofilen (`~UnixTimestamp` als _Datum/Uhrzeit_, `~HTMLBox` als _HTML-Box_).
Bei Darstellungen legt das Modul keine Variablenprofile an; vorhandene bleiben erhalten und lassen sich im Experten-Bereich mit „Nicht mehr benutzte Variablenprofile löschen“ entfernen (nur Profile, die keine Variable mehr verwendet; Verwendung z. B. in Skripten wird nicht geprüft).
Voreinstellung: bei einer neu angelegten Instanz Darstellungen, bei bestehenden Instanzen weiterhin Variablenprofile. Eine eigene Darstellung bzw. ein eigenes Profil an einer Variable hat Vorrang.

#### Aktionen im Konfigurationsformular

| Bezeichnung                | Beschreibung |
| :------------------------- | :----------- |
| Experten-Bereich           | Variablenprofile erneut einrichten bzw. nicht mehr benutzte löschen (nicht bei _Mitteilungs-Regeln_) |

#### Geheimnisse im Debug

Parameter (z. B. _Skript-Parameter_ eines Benutzers oder _Params_ eines Empfängers) werden im Debug über `MaskSecrets()` ausgegeben: Werte von Feldern, deren Name z. B. `token`, `secret`, `pass` oder `apikey` enthält, erscheinen als `***`. Im Panel _Protokollierung und Debug_ können sie für eine begrenzte Zeit unmaskiert angezeigt werden (_Geheimnisse im Debug anzeigen_).

### Variablen

#### Mitteilungs-Basis (_NoticeBase_)

| Ident                       | Typ          | Bezeichnung |
| :-------------------------- | :------      | :---------- |
| AllAbsent                   | boolean      | alle abwesend |
| LastGone                    | string       | zuletzt gegangen |
| FirstCome                   | string       | zuerst gekommen |
|                             |              | |
| PresenceState_\<*Kürzel*\>  | integer      | Präsenz-Status von ... |
|                             |              | |
| Notices                     | HTML-Box     | Mitteilungen |
| Data                        | Medienobjekt | Daten |

#### Mitteilungs-Regeln (_NoticeRule_)

#### Mitteilungs-Ereignis (_NoticeEvent_)

| Ident                       | Typ          | Bezeichnung |
| :-------------------------- | :------      | :---------- |
| EventStarted                | integer      | Auslöse-Zeitpunkt |

### Variablenprofile

Es werden folgende Variablenprofile angelegt (nur ohne Darstellungen, s. _[1]_):
* Boolean<br>
Notice.YesNo

* Integer<br>
Notice.Presence

## 6. Anhang

GUIDs

- Modul: `{1E92B006-FB7D-6020-B296-2F31BC2892C4}`
- Instanzen:
  - NoticeBase: `{4CF21C1E-B0F8-5535-8B5D-01ADDDB5DFD7}`
  - NoticeRule: `{2335FF1E-9628-E363-AAEC-11DE75788A13}`
  - NoticeEvent: `{BF681BDA-E2C7-3175-6671-6D6E570BCDAA}`

## 7. Versions-Historie

Die Versions-Historie ist im [Changelog](CHANGELOG.md) dokumentiert.
