# slideText
Ausklappinhalt per Klick

## Funktionalität
Das slideText Plugin realisiert animiertes Aus- und Einblenden von Inhalt per Klick.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das slideText Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[slideText-master.zip](https://github.com/devmount-mozilo/slideText/archive/master.zip) [~31 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte slideText Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner slideText in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte slideText Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {slideText|<toclick>|<toshow>}

Fügt den gewünschten Inhalt ein.

1. Parameter `<toclick>`:
Inhalt, welcher angeklickt werden soll. Es können Text, Bilder, moziloSyntax und HTML notiert werden. Wird hier nichts angegeben, gibt das Plugin eine Meldung aus.
2. Parameter `<toshow>`:
Inhalt, welcher ausgeklappt werden soll. Es können ebenfalls Text, Bilder, moziloSyntax und HTML notiert werden.

Wird keiner der optionalen Parameter gesetzt `{FileInfo|<file>}`, so wird lediglich der Downloadlink eingefügt.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Format
- _Dauer der Animation_: Ein Wert zwischen 0 und 9999, bezeichnet die Dauer in Millisekunden (Defaultwert ist 400).
- _Art der Animation_: Mögliche Werte sind:
    - `swing`: Beschleunigte Bewegung
    - `linear`: Gleichmäßige Bewegung

## Beispiel

    {slideText|Wer gewann die Basketball-Weltmeisterschaft 2010?|Die Vereinigten Staaten.}

Ausgabe:

![slidetext](https://cloud.githubusercontent.com/assets/5441654/24478724/3b184d26-14dc-11e7-92f3-42e2462907bc.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3, oder frei nach Wahl jede folgende Version. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
http://api.jquery.com/toggle/

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>