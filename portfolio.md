# Lernjournal Filip

## Tag 1

Heute gab es eine Einführung in das Modul, bei der wir wichtige Fachbegriffe wiederholt haben. Ein Schwerpunkt lag auf der Normalisierung von Tabellen, damit Daten strukturiert und konsistent gespeichert werden können. Zum Abschluss haben wir MariaDB bzw. XAMPP installiert, um lokal auf dem eigenen Laptop mit Datenbanken arbeiten zu können.

## Tag 2

Ich habe heute gelernt, wie XAMPP aufgebaut ist und wie man erste Befehle über die Konsole ausführt. Zusätzlich haben wir uns mit Generalisierung und Spezialisierung im ERD-Design beschäftigt, um komplexere Datenbankstrukturen modellieren zu können. Dabei ist mir aufgefallen, dass MariaDB nicht optimal mit MySQL Workbench zusammenarbeitet, was etwas mühsam war. Ausserdem haben wir mit DDL begonnen und erste eigene Tabellen erstellt.

## Tag 3

Heute haben wir die Arbeit mit der Konsole sowie Umgebungsvariablen vertieft, damit Befehle systemweit funktionieren. Danach folgte eine Einführung in DML, insbesondere mit den Befehlen SELECT und INSERT zum Auslesen und Speichern von Daten. Auch verschiedene Datentypen sowie das Thema Rekursion in Datenbanken wurden behandelt.

**Aufgabe INSERT:**
- a: `insert into kunden values (null, 'heinrich', 'schmidt', 2, 'zürich');`
- b: `insert into kunden values (null, 'sabine', 'müller', 2, 'bern')`
- d: `insert into kunden (nachname) values ('maier')`

## Tag 4

Am Nachmittag haben wir die erste Lernkontrolle (LB1) geschrieben, die etwa eine Stunde dauerte. Anschliessend haben wir mit den Grundlagen der Mengenlehre begonnen, welche wichtig für das Verständnis von Joins ist. Zudem haben wir gelernt, wie man mehrere Tabellen miteinander verknüpft, um komplexere Abfragen zu erstellen.

**Lösungen Mengenlehre:**

- Aufgabe 1:
  - a → true
  - b → false
  - c → true
  - d → false
  - e → false

- Aufgabe 2:
  - a → {2;5}
  - b → {1;2;3;4;5;7;9}
  - c → {1;3;4}
  - d → {2}
  - e → {3;7;9}

## Tag 5

Heute lag der Fokus auf Datenintegrität und Foreign-Key-Constraints. Wir haben gelernt, wie man mit SELECT und WHERE gezielt Daten filtert und sortiert. Dabei wurde auch der Unterschied zwischen skalaren und nicht-skalaren Abfragen erklärt: Erstere liefern einen einzelnen Wert, während letztere eine Ergebnismenge zurückgeben. Zusätzlich haben wir Aufgaben zur referenziellen Integrität bearbeitet.

## Tag 6

Das Thema des Tages waren Subqueries, also Abfragen innerhalb anderer Abfragen. Ausserdem haben wir uns damit beschäftigt, wie man grosse Datenmengen effizient importiert. Mit dem Befehl `LOAD DATA INFILE` konnten wir CSV-Dateien schnell in die Datenbank einlesen, ohne jede Zeile manuell einfügen zu müssen.

## Tag 7

Heute ging es um Datensicherung und Backup-Strategien. Wir haben sogenannte Dumps unserer Datenbanken erstellt, um Datenverluste zu vermeiden. Abschliessend haben wir geübt, wie man externe Daten in eine bereits normalisierte Datenbank importiert, ohne die bestehende Struktur zu beschädigen.


## Tag 9

Für LB2 lernen und LB2 schreiben.