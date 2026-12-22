# Ladestation-Auswertungs-Tool

## Projektbeschreibung

Ihr Kunde ist im Energiesektor tätig und betreibt verschiedene e-Ladestationen. Jede Ladestation schreibt ein Logfile mit gewissen Daten wie Lade-Startzeit, Lade-Endzeit, abgegebene Energiemenge, etc..
Der Kunde möchte ein Tool, mit dem er solche Logfiles verarbeiten und gewissen Informationen daraus ziehen kann.
Derzeit betreibt ihr Kunde 3 unterschiedliche Ladestationstypen, er plant in naher Zukunft 2 weitere Ladestationstypen anzuschaffen, somit wünscht sich der Kunde eine leichte Erweiterbarkeit ihres Programmes.
Die unterschiedlichen Ladestationstypen schreiben unterschiedliche Logfiles.

---

## Eingabedateien

Dateiformat ist jeweils **UTF-8**. Es ist davon auszugehen, dass die Dateien konsistent und keine Fehler beinhalten.
Es können Kommentare vorkommen (Erstes Zeichen ein #), allerdings ist sichergestellt, dass die erste Zeile einer Datei keine Kommentare beinhaltet. Alle Zeit/Datumangeaben sind im UTC Format. Es kann davon ausgegangen werden, dass pro Logfile max 100 Ladezyklen vorkommen können.

Ladestationstyp 1:
<Zeitstempel der Logmeldung>,CHARGE_START=<Zeitstempel Beginn>,CHARGE_END=<Zeitstempel Ende>,ENERGY=<abgegebene Energiemenge in kWh>

- Die Daten sind mit "," getrennt
- Erster Teil ist der Zeitstempel des Logbuch-Eintrages
- Zweiter Teil besteht aus dem Event-Namen "CHARGE_START=", gefolgt von dem Zeitstempel, wann die Ladestation angefangen hat zu laden
- Dritter Teil besteht aus dem Event-Namen "CHARGE_END=", gefolgt vom Zeitstempel, wann kein Ladestrom mehr geflossen ist
- Letzter Teil besteht aus dem Keyword "ENERGY=", gefolgt von der abgegebenen Energiemenge in kWh für diesen Ladevorgang

Beispiel:

```
# Station State Changed to SLEEPING
2026-12-22T08:14:06.244Z,CHARGE_START=2026-12-22T06:01:03.442Z,CHARGE_END=2026-12-22T08:14:05.123Z,ENERGY=42.432
2026-12-22T10:55:10.255Z,CHARGE_START=2026-12-22T09:05:02.123Z,CHARGE_END=2026-12-22T10:55:00.134Z,ENERGY=47.213
# Station State Changed to SLEEPING
2026-12-23T07:11:12.664Z,CHARGE_START=2026-12-23T06:01:04.153Z,CHARGE_END=2026-12-23T07:12:10.344Z,ENERGY=56.141
```

Ladestationstyp 2:
<Zeitstempel Beginn>|<Zeitstempel Ende>|<Energiemenge in kWh>

- Die Daten sind mit "|" getrennt
- Es können Kommentare vorkommen, die mit "#" als erstes Zeichen in der Zeile beginnen
- Erster Teil ist der Zeitstempel des Ladebeginns
- Zweiter Teil ist der Zeitstempel des Ladeendes
- Letzter Teil ist die abgegebene Energiemenge in kWh

Beispiel:

```
# Logfile from 22.12.2026
2026-12-22T06:01:03.442Z|2026-12-22T08:14:05.123Z|42.43
2026-12-22T09:05:02.123Z|2026-12-22T10:55:00.134Z|47.21
```

Ladestationstyp 3:
<Daten im JSON Format mit "start" = Ladezeitstart, "end" = Ladezeitende, "energy" abgegeben Menge in kWh>

- Jede Zeile beinhaltet einen Ladevorgang im JSON Format oder einen Kommentar (beginnt mit #)

```
{"start": "2026-12-22T06:01:03.442Z", "end": "2026-12-22T08:14:05.123Z", "energy": 42.43}
# ERROR - 01 - 1324
{"start": "2026-12-22T09:05:02.123Z", "end": "2026-12-22T10:55:00.134Z", "energy": 47.23}
```

---

## Anforderungen

### 1. Datei einlesen & verarbeiten

Es soll möglich sein, eine oder mehrere Dateien einzulesen, idealerweise so, dass das Programm erkennt um welchen Ladestationstyp es sich handelt. Für die weitere Verarbeitung sind Tag, Ladedauer und Energie interessant.

### 2. Ausgabe/Auswertung (pro Datei)

Es soll ausgegeben werden, wie lange alle Lade-Sessions zusammen gedauert haben, sowie wieviel Energie verbraucht wurde (Gesamtenergie), sowie eine Auflistung mit Energie pro Tag (Startdatum entscheidet über den Tag).
Beispiel:

```
Datei:          station_01.log
Sessions:       3
Gesamtdauer:    244 Minuten
Gesamtenergie:  145.786 kWh

Energie pro Tag:
  2026-12-22:   89.645 kWh  (2 Sessions)
  2026-12-23:   56.141 kWh  (1 Session)
```

---

### 3. Persistenz

Die eingelesenen Daten sollen in einer beliebigen Form (z.B. Datenbank) gespeichert werden. Gespeichert werden müssen die Daten der einzelnen Lade-Sessions wie Start-, End-Zeit sowie Energiemenge. Ein erneutes Einlesen derselben Datei darf die Statistik erhöhen und muss somit nicht verhindert werden.

---

### 4. Persistente Statistik

Es muss möglich sein, eine Statistik über alle Daten, die in der Persistenz vorhanden sind anzuzeigen, dabei soll die Ausgabe folgende Daten beinhalten:

- Anzahl Ladesession
- Gesamtdauer aller Ladesessions zusammen
- Gesamtenergie aller Ladesessions zusammen

Beispielausgabe:

```
Sessions:        19
Gesamtdauer:    14:16:43
Gesamtenergie:  512.43 kWh
```

---

## Technische Vorgaben

- Programmiersprache frei wählbar
- Code muss:
  - sauber strukturiert sein
  - logisch getrennt sein (Parsing, Logik, Speicherung)
  - dokumentiert sein (Funktionen, Parameter, Rückgabewerte)

---

## Testen

- Funktionale Tests durchführen

---

## Abgabe

Die Abgabe muss enthalten:

- Lauffähiges Programm
- Vollständiger Quellcode
- Diese README-Datei mit:
  - Anleitung zur Ausführung
  - Beispielbefehle

---

## Rahmenbedingungen

- Internet nur für Recherche und Dependencies
- Keine KI-generierten Lösungen oder fremder Code
- Keine eigenen Geräte erlaubt
- Verstöße führen zur negativen Bewertung

---
