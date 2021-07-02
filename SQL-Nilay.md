###  4.1.3.1 [ausgabeverbessern - einstieg_ausgabe](https://www.inf-schule.de/information/datenbanksysteme/terra/ausgabeverbessern/einstieg_ausgabe)
###  Aufgabe 1:
`SELECT land.Name, ort.Einwohner, ort.Name`
  `FROM ort, land`
 `WHERE land.HauptONR = ort.ONR`
 `ORDER BY ort.Einwohner DESC`
* Was gibt der SQL-Befehl aus?
 Der Befehl gibt den Namen des Landes, die Einwohnerzahl und die Hauptstadt aus.
* Welches Problem gibt es mit den Spaltenüberschriften?
 Das Problem bei der Überschrift liegt hierbei, dass für Das Land und die Hauptstadt die Überschrift "Name" verwendet wird.

### Aufgabe 2 
Liste die Länder Namen in denen es Millionenstädte gibt

~~~
 SELECT ort.Name, land.Name, ort.Einwohner FROM ort JOIN land ON ort.LNR=land.LNR 
 WHERE ort.Einwohner > 10000000 ORDER BY ort.Einwohner DESC;
~~~

A 5) Orte > 10 Mio Einwohner mit Land absteigend sortiert
     Orte > 1 Mio Einwohner in Europa
     Orte > 1 Mio Einwohner Where Land Einwohner < 10 Mio
     Haupstädte der Länder




~~~
SELECT ort.Name, ort.Einwohner, land.Name, kontinent.name FROM ort JOIN land ON ort.LNR=land.LNR JOIN kontinent ON land.KNR = kontinent.KNR 
WHERE ort.Einwohner >= 1000000 AND kontinent.name = 'Europa' ORDER BY ort.Einwohner DESC;

SELECT ort.Name, ort.Einwohner, land.Einwohner FROM ort JOIN land ON ort.LNR = land.LNR WHERE ort.Einwohner > 1000000 AND land.Einwohner < 10;
~~~

1.)
SELECT ort.Name, ort.Breite FROM ort JOIN land ON ort.LNR = land.LNR WHERE Breite > 65 ORDER BY ort.Breite DESC; 

2.)
`SELECT land.Name FROM land JOIN ort ON HauptONR = ONR WHERE ort.Breite < 0; `


``SELECT ort.Name, ort.Breite FROM ort JOIN land ON ort.LNR = land.LNR WHERE Breite > 65 ORDER BY ort.Breite DESC; ``

2 .)
SELECT fluss.Name FROM fluss
JOIN stadtfluss ON fluss.FNR = stadtfluss.FNR
JOIN ort ON stadtfluss.ONR = ort.ONR
WHERE ort.Name like 'Hann. Münden';

3 .)
SELECT ort.Name, stadtfluss.KM FROM ort
JOIN stadtfluss ON ort.ONR = stadtfluss.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
WHERE ort.Landesteil like 'Rheinland-Pfalz' AND fluss.Name like 'Rhein'
ORDER BY stadtfluss.KM ASC;

4 .)
SELECT DISTINCT land.Name FROM land
JOIN ort ON land.LNR = ort.LNR
JOIN stadtfluss ON ort.ONR = stadtfluss.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
WHERE fluss.Name like 'Donau';


5 .)
SELECT DISTINCT fluss.Name FROM fluss
JOIN stadtfluss ON fluss.FNR = stadtfluss.FNR
JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN land on ort.LNR = land.LNR
WHERE land.Name like 'Deutschland';

6 .)

CREATE TABLE sprache (
SprachID int NOT NULL AUTO_INCREMENT PRIMARY KEY,
Name varchar(255) NOT NULL
);

CREATE TABLE laendersprache (
FOREIGN KEY (LNR) REFERENCES land(LNR) PRIMARY KEY,
FOREIGN KEY (SprachID) REFERENCES sprache(SprachID),
Anteil float(3,2)
);


### Aufgabe 1
Wie viele Orte sind insgesamt in der Datenbank? : `SELECT Count(*) FROM ort`
Wie viele Orte sind davon in Frankreich? :` SELECT Count(*) FROM ort, land WHERE ort.LNR = land.LNR AND land.Name = 'Frankreich'`
Was ist die durchschnittliche Einwohnerzahl der französischen Orte? :  `SELECT land.Name AS Land, AVG(ort.Einwohner) AS Einwohner_AVG FROM ort, land WHERE land.LNR = ort.LNR AND land.Name = 'Frankreich'`

### Aufgabe 2
In welchen Staaten liegen Millionenstädte (mehr als 1 Mio. Einwohner)?
Zähle die Anzahl der Städte pro Land!

Erweiterung: Sortiere nach der Anzahl der Städte absteigend.
`SELECT land.Name AS Land, Count() AS Anzahl FROM land, ort WHERE land.LNR = ort.LNR AND ort.Einwohner > 1000000 GROUP BY land.Name ORDER BY Count() DESC`



## Soziales Netzwerk



## 4.2 Datenbank für soz. Netzwerke


### 4.2.3 Datenbank für Soz. Netzwerk / Verbessern der Ausgabe / [Einstieg - Probleme der Ausgabe] 
(https://www.inf-schule.de/information/datenbanksysteme/gbuch/ausgabeverbessern/einstieg_ausgabe)


### 4.2.2.3: Datenbank für Soz. Netzwerk (gbuch) / Verknüpfen von Daten / [Einstieg - Daten zuordnen](https://www.inf-schule.de/information/datenbanksysteme/gbuch/datenverknuepfen/einstieg_daten_zuordnen)

1): SELECT * FROM benutzer WHERE Name like 'Lindemann' AND WHERE Ort like 'Bingen am Rhein'
2): SELECT * FROM bild WHERE Nutzer like '%Bülow'
* Es wurden mehrere treffer erziehlt mit dem Nachnamen Bülow


### 4.2.2.4 Fachkonzept - Beziehungen zwischen Tabellen


### Einstieg in Soziales Netzwerk 4.2.1.1
### Aufgabe 2

Welche Vorteile bringt dieses Vorgehen? Welche Probleme entstehen dabei?

Vorteile: 
Alle Datensätze sind schneller gefüllt und zentral ereichbar

Nachteile: 
Datensätze können sich doppeln
wenn jeder nach seinem System eintragungen macht und die Struktur auf jedem Blatt unterschiedlich ist, könnte es zu Unstimmigkeiten kommen.

Einstieg- Datenabfrage 

### Aufgabe 1
Was bedeuten die einzelnen Teile (SELECT / FROM / WHERE) des SQL-Befehls?
SELECT = Erlaubt einen bestimmten oder unbestimmten Teil auszuwählen
FROM = Sagt in dieser Query aus welcher Tabelle die Daten kommen
WHERE = Legt die Bedingung fest nach den die Tabelle gefiltert wird 

### Aufgabe 2

a: `SELECT *`
  `FROM benutzer`
 `WHERE ort = 'Speyer`'

b:` SELECT  Name, GebDat`
  `FROM benutzer`
 `WHERE ort = 'Mainz'`

### 4.2.1.6 Übungen
### Aufgabe 1
SchülerID (int), Vorname (varchar(70)), Nachname (varchar(70)), (Gebutsdatum(TIMESTAMP)), SchulMail (Varchar(100))

1, Ana, Schulz, 2000-01-01 00:00:00, ana.schulz@schule.com
2, Max, Mustermann, 1910-12-31 23:59:59, max.mustermann@schule.com

### Aufgabe 2
Es dürfen nur einfach Werte und keine Listen gespeichert werden.
In dieser Tabelle wurden bei den Fächern und der KFZ Listen gespeichert.

Aufgabe 3
`SELECT Name, Vorname, GebDat FROM benutzer ORDER BY GebDat DESC`

Aufgabe 4
`SELECT Name, Email FROM benutzer WHERE Ort like 'Pirmasens'`

Aufgabe 5
`SELECT Nutzer, Name FROM bild WHERE Name like 'bus.jpg'`

Aufgabe 6
`SELECT Name, Vorname FROM benutzer WHERE Email like '%@oohay.de'`

Aufgabe 7
`SELECT Name, Vorname FROM benutzer WHERE Strasse OR HausNr OR Ort IS NULL`

Aufgabe 8
`SELECT Name FROM gruppe WHERE Name like '%FCK%' ORDER BY Name DESC`

Aufgabe 9
`SELECT Name, Vorname, GebDat FROM benutzer WHERE GebDat < '1980-1-1'`


### 4.2.2.3: Datenbank für Soz. Netzwerk (gbuch) / Verknüpfen von Daten / [Einstieg - Daten zuordnen](https://www.inf-schule.de/information/datenbanksysteme/gbuch/datenverknuepfen/einstieg_daten_zuordnen)

Aufgabe 1
SELECT * FROM benutzer WHERE Name like 'Lindemann' AND WHERE Ort like 'Bingen am Rhein'

Aufgabe 2

 SELECT * FROM bild WHERE Nutzer like '%Bülow'
* Es wurden mehrere treffer erziehlt mit dem Nachnamen Bülow


### Aufgabe 3 
`SELECT * FROM benutzer, bild `
cross join

### Aufgabe 4
`SELECT * FROM benutzer WHERE PNR=PNR `
Hierbei liegt ein Identifizierungsproblem vor

### a
` SELECT * FROM benutzer, bild WHERE benutzer.PNR=bild.PNR AND bild.Name like 'bus.jpg' `
### b
` SELECT * FROM benutzer, bild WHERE benutzer.PNR=bild.PNR AND benutzer.Name like 'Klöbner' `
### c
 `SELECT benutzer.Ort, bild.Name FROM benutzer, bild WHERE benutzer.PNR=bild.PNR ORDER BY benutzer.Ort`
### a
` SELECT benutzer.Name, blog.Nachricht FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY blog.Erstellt DESC`
### b
` SELECT benutzer.Name, blog.Nachricht FROM benutzer, blog WHERE benutzer.PNR=blog.PNR AND benutzer.Name like 'Klöbner' ORDER BY blog.Erstellt DESC`
### c
` SELECT benutzer.Name, blog.Nachricht, bild.Name, blog.Erstellt FROM benutzer, blog, bild WHERE benutzer.PNR=blog.PNR AND blog.Erstellt > '2013-4-1' ORDER BY blog.Erstellt DESC;`


###  Verbessern der Ausgaben

Aufgabe 1
`SELECT CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Name FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Name`

Aufgabe 2
`SELECT benutzer.Name, DATEDIFF(NOW(),blog.Erstellt) AS Tage FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Tage DESC`

Aufgabe 3
`SELECT benutzer.Name, DAYNAME(blog.Erstellt) AS Wochentag FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Wochentag DESC`



### 4.2.4.3 Beziehungstabellen
Aufgabe 1

SELECT benutzer.Name, benutzer.Vorname, gruppe.Name FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR JOIN gruppe ON mitglied.GNR = gruppe.GNR WHERE benutzer.Name LIKE 'Lindemann' AND benutzer.Vorname LIKE 'Erwin';

Aufgabe 2

` SELECT gruppe.Name, CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Name FROM benutzer, gruppe, mitglied WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND gruppe.Name like 'Schule ist auch Arbeit'`

Aufgabe 3

`SELECT gruppe.Name, CONCAT(benutzer.Vorname,' ',benutzer.Name) AS Name, mitglied.Beitritt FROM benutzer, gruppe, mitglied WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND gruppe.Name like 'Mens sana in campari soda' ORDER BY mitglied.Beitritt ASC`

Aufgabe 4 

`SELECT gruppe.Name, bild.Kategorie FROM benutzer, bild, mitglied, gruppe WHERE benutzer.PNR=bild.PNR AND benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND bild.Kategorie like 'Auto'`

### 4.2.5.3 Ergebnisse Zusammenfassen

Aufgabe 1 
 * a : `SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie`
 * b :` SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie ORDER BY Anzahl DESC`
 * c : `SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie HAVING Anzahl > 5 ORDER BY Anzahl DESC`


Aufgabe 2

 * a : `SELECT benutzer.Ort, COUNT(*) AS Anzahl FROM benutzer GROUP BY benutzer.Ort ORDER BY Anzahl DESC`
 * b : `SELECT benutzer.Ort, COUNT(*) AS Anzahl FROM benutzer GROUP BY benutzer.Ort HAVING Anzahl > 10 ORDER BY Anzahl DESC`

Aufgabe 3

 * `SELECT CONCAT(benutzer.Vorname,' ',benutzer.Name) AS Name, MAX(blog.Erstellt) FROM benutzer, blog WHERE benutzer.PNR=blog.PNR GROUP BY Name`

Soziales Netzwerk - Beziehungen innerhalb Tabellen
4.2.6.6

Aufgabe 1

` SELECT werber.Name, werber.Vorname FROM benutzer AS neuer, benutzer AS werber WHERE neuer.WerberPNR = werber.PNR AND neuer.Email like 'lindemannerwin71@elgoog.com'`

Aufgabe 2

`SELECT freund.* FROM benutzer, freund WHERE benutzer.Name like 'Böhmer' AND benutzer.Vorname like 'Siegmund' AND (benutzer.PNR=freund.PNR1 OR benutzer.PNR=freund.PNR2) ;freund2 view: SELECT freund2.* FROM freund2, benutzer WHERE benutzer.Name='Böhmer' AND benutzer.Vorname='Siegmund' AND benutzer.PNR=freund2.PNR1`

Aufgabe 3

` SELECT COUNT(*) AS AnzahlFreunde FROM benutzer, freund WHERE benutzer.Name like 'Hagedorn' AND benutzer.Vorname like 'Norbert' AND (benutzer.PNR=freund.PNR1 OR benutzer.PNR=freund.PNR2) ;`

` SELECT COUNT(*) AS AnzahlFreunde FROM freund2, benutzer WHERE benutzer.Name='Hagedorn' AND benutzer.Vorname='Norbert' AND benutzer.PNR=freund2.PNR1`

Aufgabe 4

`SELECT COUNT(*) AS AnzahlWerber FROM benutzer, hierarchie WHERE benutzer.PNR=hierarchie.ElternPNR AND benutzer.Name='Winkelmann' AND benutzer.Vorname='Paul'`


### 4.2.7.3  Fehlende Join Partner 

* Aufgabe 1 `SELECT Name, InitiatorPNR FROM gruppe WHERE InitiatorPNR IS NULL`

* Aufgabe 2 `SELECT Name, InitiatorPNR FROM gruppe WHERE InitiatorPNR IS NOT NULL`

* Aufgabe 3 `SELECT gruppe.Name, CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Nutzer FROM benutzer LEFT OUTER JOIN gruppe ON benutzer.PNR=gruppe.InitiatorPNR ORDER BY Nutzer ASC`

* Aufgabe 4 `SELECT CONCAT(benutzer.Name, ', ', benutzer.Vorname) AS Benutzer, COUNT(gruppe.GNR) AS Erstellte_Gruppen FROM benutzer LEFT JOIN gruppe ON benutzer.PNR = gruppe.InitiatorPNR GROUP BY benutzer.Name ORDER BY benutzer.Name`

### 4.5.1

Aufgaben zum Aufwärmen

1: `SELECT * FROM person WHERE Vorname='Emma'`

2: `SELECT * FROM haushalt WHERE Ort='Mainz'`

3: `SELECT * FROM person, haushalt WHERE person.HNR=haushalt.HNR AND haushalt.Ort='Mainz' ORDER BY person.Name ASC`

4: `SELECT haushalt.Ort, COUNT(*) AS Anzahl FROM haushalt GROUP BY haushalt.Ort`

5: `SELECT haushalt.Ort, COUNT(person.PNR) AS Anzahl FROM haushalt, person GROUP BY haushalt.Ort`

### 4.5.2
Aufgaben zum Kennenlernen der Datenbank

1: `SELECT * FROM artikel WHERE Naehrwert>1000`

2:

3: SELECT DISTINCT karte.ZNR FROM karte, kauf WHERE karte.ZNR=kauf.ZNR AND kauf.Tag<='4' AND kauf.Monat='4' AND kauf.Jahr='2021'

4: SELECT DISTINCT karte.ZNR, karte.Vorname, karte.Familienname FROM karte, kauf WHERE karte.ZNR=kauf.ZNR AND kauf.Tag<='4' AND kauf.Monat='4' AND kauf.Jahr='2021'

5: SELECT DISTINCT artikel.Name FROM karte, kauf, belegzeile, artikel WHERE karte.ZNR=kauf.ZNR AND kauf.KAUFNR=belegzeile.KAUFNR AND belegzeile.EAN=artikel.EAN AND karte.Familienname='Christ' AND karte.Vorname='Gernot' AND kauf.Monat='4' AND kauf.Jahr='2021'

6: `SELECT artikel.Name, COUNT(*) AS Anzahl FROM karte, kauf, belegzeile, artikel WHERE karte.ZNR=kauf.ZNR AND kauf.KAUFNR=belegzeile.KAUFNR AND belegzeile.EAN=artikel.EAN AND karte.Familienname='Christ' AND karte.Vorname='Gernot' AND kauf.Monat=4 AND kauf.Jahr=2021 GROUP BY artikel.Name`

### 4.5.4

1: `SELECT * FROM z_karte, m_person WHERE z_karte.Familienname = m_person.Name AND z_karte.Vorname = m_person.Vorname AND z_karte.GebDatum=m_person.GebDat AND z_karte.Mail=m_person.Email`

2: `SELECT z_karte.ZNR, m_person.PNR, m_person.Name, m_person.Vorname FROM z_karte, m_person WHERE z_karte.Familienname = m_person.Name AND z_karte.Vorname = m_person.Vorname AND z_karte.GebDatum= m_person.GebDat AND z_karte.Mail= m_person.Email;`


### 4.5.5

1:  `SELECT znrpnr.* FROM znrpnr JOIN m_person ON znrpnr. PNR = m_person.PNR WHERE m_person.Vorname LIKE 'Carlo' AND m_person.Name LIKE 'Winkelmann';`

2:` SELECT m_person.Name, z_kauf.Partner, CONCAT(z_kauf.Tag, '.', z_kauf.Monat, '.', z_kauf.Jahr) AS Date FROM m_person JOIN znrpnr ON m_person.PNR = znrpnr.PNR JOIN z_karte ON znrpnr.ZNR = z_karte.ZNR JOIN z_kauf ON z_karte.ZNR= z_kauf.ZNR WHERE m_person.Vorname LIKE 'Carlo' AND m_person.Name LIKE 'Winkelmann';`

### 4.5.6

1: `SELECT * FROM m_haushalt, m_person, znrpnr, z_karte, z_kauf WHERE m_haushalt.HNR=m_person.HNR AND m_person.PNR=znrpnr.PNR AND znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND m_haushalt.Ort=z_kauf.Ort`

2: `SELECT COUNT(*) AS Anzahl, m_person.PNR, m_person.Name, m_person.Vorname, z_kauf.Ort AS Kaufort, m_haushalt.Ort FROM m_haushalt, m_person, znrpnr, z_karte, z_kauf WHERE m_haushalt.HNR=m_person.HNR AND m_person.PNR=znrpnr.PNR AND znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND m_haushalt.Ort<>z_kauf.Ort GROUP BY z_kauf.Ort`













