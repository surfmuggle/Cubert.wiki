
LINK
https://www.inf-schule.de/information/datenbanksysteme/terra/relationaledb/uebungen
Aufgaben nr 1

3.) 
SELECT Einwohner , Name , Hauptstadt FROM land
ORDER BY Einwohner DESC

4.)
Select Name FROM land WHERE Kontinent = 'Europa';

5.)
Select Name FROM land WHERE Einwohner BETWEEN 10 AND 100 ORDER BY Einwohner DESC;

6.)
SELECT NAME FROM land WHERE Name LIKE '%Arm%' OR Name LIKE '%Bein%';
SELECT Name FROM ort WHERE Name LIKE '%Arm%' OR Name LIKE '%Bein%';

7.)
SELECT Name FROM ort WHERE Laenge < 7.768 AND Land LIKE 'Deutschland';

8.)
Welche Länder liegen in Asien und Australien?  // Die frage sagt aus das das gefragte land in beiden Kontinenten liegen muss,  
darum die AND abfrage

SELECT Name FROM land WHERE Kontinent = 'Asien' AND 'Australien';



Aufgaben nr 2

https://www.inf-schule.de/information/datenbanksysteme/terra/datenverknuepfen/uebungen

Stelle dir vor, du willst die folgenden Dinge in einer Datenbanktabelle speichern:

1 die in Deutschland zugelassenen Autos
2 alle zur Zeit erhältlichen Bücher
3 alle Schülerinnen und Schüler in deiner Schule
4 die Lehrerinnen und Lehrer deiner Schule
Welche Primärschlüssel könnte man dann jeweils wählen? Wo sollte man einen "künstlichen" Primärschlüssel einfügen?

1 Nummernschild
2 ISBN
3 Künstliche id = Shüler id
4 Künstliche id = Lehrer id

2.)
a.) Es wäre in der momentanen Tabelle ein möglichkeit als primärschlusser verwendet zu werdend da alle namen nur einmal vorkommen.
b.) weil viele daten sich doppeln ist es nicht gut möglich einen primärschlüssel zu bestimmen, ein künstlicher Schlüssel sollte verwendet werden
c.) Schüler
d.) Schüler id 

3.) Orte sind in der Regel einem bestimmten Land zugeordnet. Wie muss die Tabelle "ort" aus dem letzten Kapitel verändert werden,
 so dass man von dort auf die entsprechenden Länderdaten zugreifen kann?

Es wäre möglich die Ländernummer LNR in beide Tabellen ein zu fügen um eindeutig die länder zu identifizieren zu können. und diese als Primary key/foreign 
key für die identifikation zu setzten, die restlichen daten können mit einem Join übernommen werden.

4.) Formuliere SQL-Befehle für die folgenden Anfragen. Dabei reichen zunächst einmal die Tabellen land und kontinent aus:
a.) Gib alle Länder (Namen, Einwohner) aus, die in Asien liegen.
b.) Sortiere die asiatischen Länder noch nach der Einwohnerzahl absteigend.
c.) Welche europäischen Länder haben mehr als 300.000 km2 Fläche?


ALTER TABLE land ADD FOREIGN KEY (KNR) REFERENCES kontinent(KNR);

a.b. SELECT land.Name , land.Einwohner, kontinent.Name FROM land,  kontinent WHERE kontinent.Name LIKE 'Asien' ORDER BY land.Einwohner DESC;
c. SELECT land.Name, land.Flaeche FROM land WHERE land.Flaeche > 300000;




5.)
Die folgenden Abfragen beziehen sich jetzt auf alle drei Tabellen (ort, land, kontinent) der terra3-Datenbank, deren Schema du hier siehst:

a. Gib alle Orte mit mehr als 10 Mio. Einwohner mit ihren Ländern aus. Sortierung nach Einwohnerzahl absteigend.
b. Welche Orte in Europa haben mehr als 1 Mio. Einwohner?
c. Welche Orte haben mehr als 1 Mio. Einwohner und liegen in Ländern, die weniger als 10 Mio. Einwohner haben?
d. Erzeuge eine Tabelle mit den Hauptstädten der Länder.
   Hilfe: Das Attribut HauptONR in der land-Tabelle kann helfen!


a. SELECT ort.Name, land.Name, ort.Einwohner FROM ort JOIN land ON ort.LNR=land.LNR 
WHERE ort.Einwohner > 10000000 ORDER BY ort.Einwohner DESC;

b. SELECT ort.Name, ort.Einwohner, land.Name, kontinent.name FROM ort JOIN land ON ort.LNR=land.LNR JOIN kontinent ON land.KNR = kontinent.KNR 
WHERE ort.Einwohner >= 1000000 AND kontinent.name = 'Europa' ORDER BY ort.Einwohner DESC;

c. SELECT ort.Name, ort.Einwohner, land.Einwohner FROM ort JOIN land ON ort.LNR = land.LNR WHERE ort.Einwohner > 1000000 AND land.Einwohner < 10;

d. SELECT ort.Name, land.Name FROM land JOIN ort ON land.HauptONR = ort.ONR;






Aufgaben 3.)
https://www.inf-schule.de/information/datenbanksysteme/terra/ausgabeverbessern/uebungen

1.)
SELECT ort.Name, ort.Breite FROM ort JOIN land ON ort.LNR = land.LNR WHERE Breite > 65 ORDER BY ort.Breite DESC; 

2.)
SELECT land.Name FROM land JOIN ort ON HauptONR = ONR WHERE ort.Breite < 0; 


3.) Ich habe das Problem das alle Kontinente immer angezeigt werden egal wie ich die filter setze. Pls fix

SELECT kontinent.name FROM kontinent, land JOIN ort ON land.HauptONR = ort.ONR WHERE ort.Breite < 0;


SELECT kontinent.name FROM kontinent, ort, land WHERE land.HauptONR = ort.ONR AND ort.Breite < 0;

evtl lösung? gibt aber 100 mal Afrika aus
SELECT kontinent.Name FROM kontinent INNER JOIN (land INNER JOIN ort ON ort.LNR = land.LNR AND ort.Breite < 0) ON land.KNR = kontinent.KNR;
SELECT kontinent.Name FROM kontinent INNER JOIN (land INNER JOIN ort ON ort.LNR = land.LNR) ON land.KNR = kontinent.KNR WHERE ort.Breite < 0;
lösung?
SELECT DISTINCT kontinent.Name FROM kontinent, land, ort WHERE kontinent.KNR = land.KNR AND land.LNR = ort.LNR AND ort.Breite < 0;

4.)
Ich weis nicht was BSP 2 gemeint ist.









Aufgabe 4.)
https://www.inf-schule.de/information/datenbanksysteme/terra/beziehungstabelle/uebungen

1 .)
klappt noch nicht doppelter INnerjoin nicht vollständig richtig ausgeschrieben.

SELECT ort.Name FROM ort JOIN stadtfluss ON ort.ONR = stadtfluss.ONR JOIN fluss ON stadtfluss.FNR = fluss.FNR WHERE fluss.Name LIKE 'Saar';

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

4.2.1.1
https://www.inf-schule.de/information/datenbanksysteme/gbuch/relationaledb/einstieg_soznw
A1
Ich kann python noch nicht, können wir das mit dir in der Besprechung durchgehen?



4.2.1.2
A2
Vorteile: Alle datensätze sind schneller gefüllt und zentral erreichbar. 
 
Nachteile: Datensätze könnten sich doppeln , wenn jeder nach seinem system eintragungen macht 
und die struktur der Daten in jedem blatt unterschiedlich ist könnte es zu fehlern/unstimmigkeiten kommen.



4.2.1.3
A1

SELECT erlaubt einen bestimmten oder unbestimmten teil auszuwählen, FROM sagt in dieser Query aus welcher tabelle die Daten kommen sollen, WHERE legt 
die Bedingungen fest nach denen die Tablle gefiltert wird.

 
4.2.1.3
A2

SELECT ort FROM benutzer WHERE ort LIKE 'Speyer';

SELECT ort, name, GebDat FROM benutzer WHERE ort LIKE 'Mainz'



4.2.1.6

A1

SchülerID (int), Vorname (varchar(70)), Nachname (varchar(70)), (Gebutsdatum(TIMESTAMP)), SchulMail (Varchar(100))

1, Ana, Schulz, 2000-01-01 00:00:00, ana.schulz@schule.com
2, Max, Mustermann, 1910-12-31 23:59:59, max.mustermann@schule.com



A2

Es dürfen nur einfache daten in einer tabellenspalte gespeichert werden
in dieser tabelle wurden bei den Fächern und der KFZ Listen gespeichert.


A3 SELECT Name, Vorname, GebDat FROM benutzer ORDER BY GebDat DESC; 

A4 SELECT Name, Email FROM benutzer WHERE Ort like 'Pirmasens'; 

A5 SELECT Nutzer, Name FROM bild WHERE Name like 'bus.jpg'; 

A6 SELECT Name, Vorname FROM benutzer WHERE Email like '%@oohay.de'; 

A7 SELECT Name, Vorname FROM benutzer WHERE Strasse OR HausNr OR Ort IS NULL; 

A8 SELECT Name FROM gruppe WHERE Name like '%FCK%' ORDER BY Name DESC; 

A9 SELECT Name, Vorname, GebDat FROM benutzer WHERE GebDat < '1980-1-1';

4.2.2.7

A4
a.)
SELECT benutzer.Name, benutzer.Vorname, bild.PNR
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Name LIKE 'bus.jpg' 

b.)
SELECT benutzer.Name, bild.PNR, bild.Name
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE benutzer.Name LIKE '%Klöbner%'

c.)SELECT benutzer.Name, benutzer.Ort, bild.Kategorie
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Kategorie LIKE 'Landschaft'
ORDER BY benutzer.Ort AND benutzer.Name

4.2.2.7

A5
a.)
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
ORDER BY blog.Erstellt DESC;

b.)
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
WHERE benutzer.Name LIKE '%Klöbner%';

c.)
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date, bild.BildNr
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR JOIN bild ON blog.PNR = bild.PNR;


4.2.3.4
https://www.inf-schule.de/information/datenbanksysteme/gbuch/ausgabeverbessern/uebungen
A1

SELECT DISTINCT benutzer.Name
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR;

A2

SELECT blog.Erstellt, DATE(NOW()) AS Heute, 
DATEDIFF(NOW(), blog.erstellt) AS Tage
FROM blog;

A3

SELECT blog.Erstellt, 
DAYNAME(blog.Erstellt) AS Wochentag
FROM blog;

4.2.4.3

A1

SELECT benutzer.Name, benutzer.Vorname, gruppe.Name FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR WHERE benutzer.Name LIKE 'Lindemann' AND benutzer.Vorname LIKE 'Erwin';

A2

SELECT benutzer.Name, benutzer.Vorname, gruppe.Name FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR WHERE gruppe.Name LIKE 'Schule ist auch Arbeit';

A3

SELECT benutzer.Name, benutzer.Vorname, mitglied.Beitritt, gruppe.Name FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR WHERE gruppe.Name LIKE 'Mens sana in campari soda' ORDER BY mitglied.Beitritt;

A4

SELECT DISTINCT gruppe.NameFROM gruppe JOIN mitglied ON gruppe.GNR = mitglied.GNR
JOIN benutzer ON mitglied.PNR = benutzer.PNRJOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Kategorie LIKE 'Auto';

1.4.1.6 länder die an deutschland angrenzen

SELECT LandName2.Name FROM land AS LandName , nachbarland , land AS LandName2 WHERE 
LandName.LNR = nachbarland.LNR1 AND nachbarland.LNR2 = LandName2.LNR OR
LandName.LNR = nachbarland.LNR2 AND nachbarland.LNR1 = LandName2.LNR AND LandName.Name LIKE 'Deutschland'; 

Fehlermeldung kommt weil nur maximal 1 join möglich ist.

4.2.5.3
a. Wie viele Bilder sind pro Kategorie gespeichert?

SELECT bild.Kategorie, COUNT(bild.Kategorie)
FROM bild
GROUP BY bild.Kategorie

b. Sortiere nach der Anzahl absteigend.

SELECT bild.Kategorie, COUNT(bild.Kategorie)
FROM bild
GROUP BY bild.Kategorie
ORDER BY COUNT(bild.Kategorie)

c. Gib nur die Kategorien mit mehr als 5 Bildern aus.

SELECT bild.Kategorie, COUNT(bild.Kategorie)
FROM bild
GROUP BY bild.Kategorie
HAVING COUNT(bild.Kategorie)>5

## 4.2.6 Beziehungen innerhalb von Tabellen

4.2.6.6 
Wer sind die Freunde von Siegmund Böhmer?

SELECT freund2.*
  FROM benutzer, freund2
 WHERE benutzer.Name = 'Böhmer' AND benutzer.Vorname = 'Siegmund'
   AND benutzer.PNR = freund2.PNR1

### 4.2.6.6  Wie viele Freunde hat Norbert Hagedorn?

SELECT COUNT(*)
  FROM benutzer, freund2
 WHERE benutzer.Name = 'Hagedorn' AND benutzer.Vorname = 'Norbert'
   AND benutzer.PNR = freund2.PNR1

### 4.2.6.6 Wie viele Benutzer hat Herr Paul Winkelmann letztendlich geworben

SELECT COUNT(hierarchie.KindPNR) AS Anzahl
FROM hierarchie JOIN benutzer ON hierarchie.ElternPNR = benutzer.PNR
WHERE benutzer.PNR = (SELECT PNR FROM benutzer WHERE Vorname LIKE 'Paul' AND Name LIKE 'Winkelmann')
Erweiterung: Gib auch die Anzahl der Benutzer in der jeweiligen Stufe an.

SELECT COUNT(hierarchie.KindPNR) AS Anzahl, hierarchie.Stufe
FROM hierarchie JOIN benutzer ON hierarchie.ElternPNR = benutzer.PNR
WHERE benutzer.PNR = (SELECT PNR FROM benutzer WHERE Vorname LIKE 'Paul' AND Name LIKE 'Winkelmann')
GROUP BY hierarchie.Stufe

4.2.7

A1 Welche Gruppen haben keinen Initiator?

SELECT Name, InitiatorPNR
FROM gruppe 
WHERE InitiatorPNR IS NULL

A2 Gib alle Gruppen mit ihrem Initiator (sofern vorhanden) aus (Gruppenname, Benutzername)!

SELECT Name, InitiatorPNR
FROM gruppe 
WHERE InitiatorPNR IS NOT NULL

A3 Gib alle Benutzer aus sowie (sofern vorhanden) die Gruppen, die sie angelegt haben

SELECT CONCAT(benutzer.Name, ', ', benutzer.Vorname), gruppe.Name
FROM benutzer LEFT JOIN gruppe ON benutzer.PNR = gruppe.InitiatorPNR
ORDER BY benutzer.Name

A4 Gib alle Benutzer aus sowie die Anzahl der Gruppen, die sie angelegt haben.

SELECT CONCAT(benutzer.Name, ', ', benutzer.Vorname) AS Benutzer, COUNT(gruppe.GNR) AS Erstellte_Gruppen
FROM benutzer LEFT JOIN gruppe ON benutzer.PNR = gruppe.InitiatorPNR
GROUP BY benutzer.Name
ORDER BY benutzer.Name

A5 In welchen Gruppen ist der Initiator inzwischen nicht mehr Mitglied?

SELECT gruppe.Name
FROM gruppe LEFT OUTER JOIN mitglied on gruppe.InitiatorPNR = mitglied.PNR
WHERE mitglied.PNR IS NULL



4.5 Daten-Detektive


4.5.1

4.5.1 A1 Wer heißt alles mit Vornamen "Emma"?

SELECT Vorname, Name FROM person WHERE Vorname LIKE 'Emma';

4.5.1 A2 Welche Haushalte gibt es in Mainz?

SELECT person.name, person.Vorname, haushalt.HNR, haushalt.Ort FROM person JOIN haushalt ON person.HNR = haushalt.HNR
WHERE haushalt.ort LIKE 'Mainz'

4.5.1 A3 Welche Personen wohnen in Mainz?

SELECT person.name, person.Vorname, haushalt.HNR, haushalt.Ort FROM person JOIN haushalt ON person.HNR = haushalt.HNR
WHERE haushalt.ort LIKE 'Mainz' ORDER BY person.Name;

4.5.1 A4 Wie viele Haushalte gibt es in der Beispieldatenbank jeweils in einem Ort?

SELECT COUNT(HNR), Ort FROM haushalt GROUP BY Ort;

4.5.1 A5 Wie viele Personen wohnen jeweils einem Ort?

SELECT COUNT(person.PNR), haushalt.Ort FROM haushalt 
JOIN person ON person.HNR = haushalt.HNR GROUP BY haushalt.Ort;
4.5.2

4.5.2 A1 Welche Artikel haben einen Nährwert über 1000 kJ?

SELECT Name, Naehrwert FROM artikel WHERE Naehrwert > 1000;

4.5.2 A2 Welche Artikel kommen von einem deutschen Hersteller

SELECT Name AS Artikel, EANFROM artikel
WHERE EAN LIKE '40%' OR EAN LIKE '41%' 
OR EAN LIKE '42%' OR EAN LIKE '43%' OR EAN LIKE '44%';

4.5.2 A3 Welche Zahlkarten wurden vom 1. bis 4. April 2021 eingesetzt? Hilfe

SELECT DISTINCT k.ZNRFROM kauf k 
WHERE k.Jahr LIKE '2021' AND k.Monat LIKE '4'
AND (k.Tag LIKE '1'OR k.Tag LIKE '2'
OR k.Tag LIKE '3'OR k.Tag LIKE '4');

4.5.2 A4 Wem gehören diese Karten jeweils

SELECT DISTINCT k.ZNR, karte.Familienname
FROM kauf k JOIN karte ON k.ZNR = karte.ZNR
WHERE k.Jahr LIKE '2021' AND k.Monat LIKE '4'
AND (k.Tag LIKE '1' OR k.Tag LIKE '2'
OR k.Tag LIKE '3' OR k.Tag LIKE '4');

4.5.2 A5 Was hat "Gernot Christ" im April 2021 alles eingekauft? 

SELECT artikel.Name, karte.Familienname, karte.Vorname
FROM artikel JOIN belegzeile ON artikel.EAN = belegzeile.EAN
JOIN kauf ON belegzeile.KAUFNR = kauf.KAUFNR JOIN karte ON kauf.ZNR = karte.ZNR 
WHERE karte.Familienname LIKE 'Christ'
AND karte.Vorname LIKE 'Gernot' AND kauf.Jahr LIKE '2021'
AND kauf.Monat LIKE '4';

4.5.2 A6 und wie viel von jedem Artikel jeweils?

SELECT artikel.Name, COUNT(artikel.Name) AS Anzahl,
karte.Familienname, karte.Vorname
FROM artikel JOIN belegzeile ON artikel.EAN = belegzeile.EAN
JOIN kauf ON belegzeile.KAUFNR = kauf.KAUFNRJOIN karte ON kauf.ZNR = karte.ZNR 
WHERE karte.Familienname LIKE 'Christ'
AND karte.Vorname LIKE 'Gernot' AND kauf.Jahr LIKE '2021'
AND kauf.Monat LIKE '4' GROUP BY artikel.Name
ORDER BY COUNT(artikel.Name);

4.5.3 
A1 Du kannst sicherlich mit einem SQL-Befehl leicht herausfinden, welche Schokolade gemeint ist!
SELECT * FROM artikel WHERE Name LIKE '%schokolade%';

A2 Ändere den Befehl so ab, dass du die gesuchten (bzw. alle) Monate sowie die Anzahlen pro Monat angezeigt bekommst
SELECT COUNT(*) AS Anzahl, k.Monat, k.Jahr, a.Name
FROM kauf k, belegzeile b, artikel a WHERE k.KAUFNR = b.KAUFNR
AND a.EAN = b.EAN AND Partner = 'CDK-Markt' AND k.jahr   = 2020
AND b.EAN = '4000417026002' GROUP BY k.Monat ORDER BY k.Monat;


4.5.4
A1
SELECT z_karte.ZNR, m_person.PNR, m_person.Name, m_person.Vorname
FROM z_karte, m_person WHERE z_karte.Familienname = m_person.Name 
AND z_karte.Vorname = m_person.Vorname;

A2
SELECT z_karte.ZNR, m_person.PNR, m_person.Name, m_person.Vorname FROM z_karte, m_person 
WHERE z_karte.Familienname = m_person.Name AND z_karte.Vorname = m_person.Vorname
AND z_karte.GebDatum= m_person.GebDat AND z_karte.Mail= m_person.Email;



4.5.5

A1
SELECT znrpnr.* FROM znrpnr JOIN m_person ON znrpnr. PNR = m_person.PNR
WHERE m_person.Vorname LIKE 'Carlo' AND m_person.Name LIKE 'Winkelmann';

A2
SELECT m_person.Name, z_kauf.Partner,
CONCAT(z_kauf.Tag, '.', z_kauf.Monat, '.', z_kauf.Jahr) AS Date
FROM m_person JOIN znrpnr ON m_person.PNR = znrpnr.PNR
JOIN z_karte ON znrpnr.ZNR = z_karte.ZNR JOIN z_kauf ON z_karte.ZNR= z_kauf.ZNR
WHERE m_person.Vorname LIKE 'Carlo' AND m_person.Name LIKE 'Winkelmann';


4.5.6

1.)
SELECT DISTINCT p.PNR, p.Name, p.Vorname, k.Ort AS Kaufort, h.Ort AS Wohnort
FROM m_haushalt h JOIN m_person p ON h.HNR = p.HNR JOIN znrpnr z ON p.PNR = z.PNR
JOIN z_kauf k ON z.ZNR = k.ZNR WHERE h.Ort <> k.Ort

2.)
SELECT COUNT(*) AS Anzahl, p.PNR, p.Name, p.Vorname, 
k.Ort AS Kaufort, h.Ort AS Wohnort FROM m_haushalt h JOIN m_person p ON h.HNR = p.HNR
JOIN znrpnr z ON p.PNR = z.PNR JOIN z_kauf k ON z.ZNR = k.ZNR
WHERE h.Ort <> k.Ort GROUP BY k.Ort


4.5.8

1.)
SELECT k.KAUFNR, SUM(a.Naehrwert) AS "Summe Naehrwert"
FROM z_kauf k, z_belegzeile b, z_artikel a WHERE a.EAN = b.EAN
AND b.KAUFNR = k.KAUFNR GROUP BY k.KAUFNR;

2.)
SELECT z.ZNR, z.Familienname, SUM(a.Naehrwert) AS "Summe Naehrwert"
FROM z_karte z, z_kauf k, z_belegzeile b, z_artikel a
WHERE a.EAN = b.EAN AND b.KAUFNR = k.KAUFNR
AND k.ZNR = z.ZNR AND k.Monat LIKE '4' AND k.Jahr LIKE '2021'
GROUP BY z.ZNR, z.Familienname ORDER BY SUM(a.Naehrwert) DESC;

4.5.9

SELECT * FROM m_person JOIN  m_haushalt ON m_person.HNR = m_haushalt.HNR  
WHERE m_haushalt.HNR IN (7682902, 5645701, 1075001)

