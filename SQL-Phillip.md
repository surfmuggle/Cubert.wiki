
### 4.1.3.4  Verbessern der Ausgabe - [Übungen](https://www.inf-schule.de/information/datenbanksysteme/terra/ausgabeverbessern/uebungen)

Aufgabe 1
~~~
SELECT ort.Name AS Ortsname, ort.Breite AS Breitengrad, land.Name AS Landesname
FROM ort JOIN land ON ort.LNR = land.LNR
WHERE ort.Breite > 65
ORDER BY ort.Breite ASC
~~~


Aufgabe  3 Welche Länder liegen südlich des Äquators (Ausgabe des Landesnamens)?

~~~
SELECT land.Name, ort.Name
FROM land JOIN ort ON ort.ONR = land.HauptONR
WHERE ort.Breite < 0
~~~


### 4.1.4.3 Beziehungstabellen [Übungen](https://www.inf-schule.de/information/datenbanksysteme/terra/beziehungstabelle/uebungen)


Aufgabe 4
~~~
SELECT fluss.Name AS Fluss, ort.Name AS Ort
FROM stadtfluss JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
WHERE fluss.Name LIKE 'Saar'
~~~

~~~
SELECT fluss.Name AS Fluss, ort.Name AS Ort
FROM stadtfluss JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
WHERE ort.Name LIKE 'Hann. Münden'
~~~


### 4.3 Welche Orte durchfließt der Rhein in Rheinland-Pfalz? Ordne die Orte   -- nach dem Rheinkilometer.
~~~
SELECT DISTINCT fluss.Name AS Fluss, ort.Name AS Ort, stadtfluss.KM AS Kilometer
FROM stadtfluss JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
WHERE fluss.Name LIKE 'Rhein'  AND ort.Landesteil LIKE 'Rheinland-Pfalz'
ORDER BY stadtfluss.KM DESC
~~~

### 4.4 Welche Lände durchfließt die Donau
~~~
SELECT DISTINCT land.Name AS Land, ort.Landesteil
FROM stadtfluss JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
JOIN land ON land.LNR = ort.LNR 
WHERE fluss.Name LIKE 'Donau'
~~~


### 4.5  Welche Flüsse sind in Deutschland erfasst
~~~
SELECT DISTINCT fluss.Name -- , ort.Landesteil
FROM stadtfluss JOIN ort ON stadtfluss.ONR = ort.ONR
JOIN fluss ON stadtfluss.FNR = fluss.FNR
JOIN land ON land.LNR = ort.LNR 
WHERE land.Name LIKE 'Deutschland'
~~~

## 4.1.4 Beziehungstabellen

### 4.1.4.3 Übungen

Entwerfe eine Erweiterung der Datenbank für folgende Aufgabe:

Es sollen die Sprachen der Erde erfasst werden. Für jedes Land wird dabei zugeordnet, welche Sprache(n) dort gesprochen werden. Als zusätzliche Information kann man speichern, wie viel Prozent der Bevölkerung jeweils die Sprache sprechen.


## 4.1.5. Ergebnisse Zusammenfassen


##4.1.5.4 Übungen
### 5.4.1.a Wie viele Orte sind insgesamt in der Datenbank?
~~~
SELECT Count(*)
FROM ort
~~~

### 5.4.1.b Wie viele Orte sind davon in Frankreich?
~~~
SELECT Count(*)
FROM ort, land
WHERE ort.LNR = land.LNR
AND land.Name = 'Frankreich'
~~~

### 5.4.1.c Was ist die durchschnittliche Einwohnerzahl der französischen Orte?
~~~
SELECT land.Name AS Land, AVG(ort.Einwohner) AS Einwohner_AVG
  FROM ort, land
WHERE land.LNR = ort.LNR
AND land.Name = 'Frankreich'
~~~

### 5.4.2 In welchen Staaten liegen Millionenstädte
~~~
SELECT land.Name AS Land, Count(*) AS Anzahl
FROM land, ort
WHERE land.LNR = ort.LNR
AND ort.Einwohner > 1000000
GROUP BY land.Name
ORDER BY Count(*) DESC
~~~

### 5.4.3 Wie viele Einwohner haben die Länder eines Kontinents im Schnitt / minimal / maximal?
~~~
SELECT kontinent.Name AS Kontinent, 
AVG(land.Einwohner) AS AVG_Einwohner,
MIN(land.Einwohner) AS Min_Einwohner,
MAX(land.Einwohner) AS MAX_Einwohner
FROM land, kontinent
WHERE land.KNR = kontinent.KNR
GROUP BY kontinent.Name
~~~

### 5.4.4 Welche Orte liegen an mehr als einem Fluss?
~~~
SELECT land.Name AS Land, ort.Name AS Stadt, COUNT(*) AS Anzahl
  FROM land, ort, stadtfluss, fluss
  WHERE land.LNR = ort.LNR
  AND ort.ONR = stadtfluss.ONR
  AND fluss.FNR = stadtfluss.FNR
GROUP BY land.Name, ort.Name
HAVING COUNT(*)>=2
ORDER BY COUNT(*) DESC, land.Name
~~~


### 5.4.5 Wie viele Flüsse fließen durch Deutschland 
~~~
SELECT COUNT(DISTINCT fluss.Name) AS Flüsse
FROM land, ort, stadtfluss, fluss
WHERE land.LNR = ort.LNR
AND ort.ONR = stadtfluss.ONR
AND fluss.FNR = stadtfluss.FNR
AND land.Name = 'Deutschland'
~~~

### 5.4.6 Summiere die Einwohner der Orte der asiatischen Länder pro Land.
~~~
SELECT land.Name, land.Einwohner, SUM(ort.Einwohner) AS Ortssumme
FROM land, ort
WHERE land.LNR = ort.LNR
GROUP BY land.Name
ORDER BY land.Einwohner DESC
~~~

### 5.4.7 Welche Orte in Frankreich liegen jeweils am weitesten im Norden, Osten, Süden und Westen?
~~~
SELECT ort.*
FROM ort JOIN land on land.LNR = ort.LNR
WHERE land.Name LIKE 'Frankreich'

AND 
(ort.Laenge = (SELECT MAX(ort.Laenge) 
FROM ort JOIN land ON land.LNR = ort.LNR
WHERE land.Name LIKE 'Frankreich')

OR ort.Laenge= (SELECT MIN(ort.Laenge) 
FROM ort JOIN land ON land.LNR = ort.LNR
WHERE land.Name LIKE 'Frankreich')

OR ort.Breite= (SELECT MIN(ort.Breite) 
FROM ort JOIN land ON land.LNR = ort.LNR
WHERE land.Name LIKE 'Frankreich')

OR ort.Breite= (SELECT MAX(ort.Breite) 
FROM ort JOIN land ON land.LNR = ort.LNR
WHERE ort.LNR LIKE 'F'))
~~~


## 4.1.6.4 Übungen
 
### 6.4.1 In welchen Fluss mündet die Amper?
~~~
SELECT zufluss.Name AS Zufluss, ziel.Name AS Ziel
  FROM fluss AS ziel, fluss AS zufluss
 WHERE zufluss.ZielFNR = ziel.FNR
   AND zufluss.Name = 'Amper'
~~~

### 6.4.2 Welche Länder grenzen an Deutschland (mit Ausgabe der Ländernamen)?
~~~
SELECT l1.Name AS Land, l2.Name AS Nachbarland
FROM land l1 JOIN nachbarland n1 ON l1.LNR = n1.LNR1 
JOIN land l2 ON n1.LNR2 = l2.LNR
WHERE n1.LNR1 LIKE 'D'

UNION

SELECT l2.Name AS Land, l1.Name AS Nachbarland
FROM land l1 JOIN nachbarland n1 ON l1.LNR = n1.LNR1 
JOIN land l2 ON n1.LNR2 = l2.LNR
WHERE n1.LNR2 LIKE 'D'
~~~

### 6.4.3 Welche österreichischen Flüsse münden in die Donau?
~~~
SELECT DISTINCT zufluss.Name AS Zufluss, ziel.Name AS Ziel, land.Name AS Land
  FROM fluss AS ziel, fluss AS zufluss JOIN stadtfluss ON zufluss.FNR = stadtfluss.FNR JOIN ort ON stadtfluss.ONR = ort.ONR JOIN land ON ort.LNR = land.LNR
 WHERE zufluss.ZielFNR = ziel.FNR
   AND ziel.Name = 'Donau'
   AND land.Name LIKE 'Österreich'
~~~

### 6.4.4 Welche Länder haben Nachbarn in anderen Kontinenten?
~~~
SELECT l1.Name AS Land1, k1.Name AS Kontinent1,
       l2.Name AS Land2, k2.Name AS Kontinent2
FROM land l1 JOIN kontinent k1 ON  l1.KNR = k1.KNR 
             JOIN nachbarland n1 ON l1.LNR = n1.LNR1 
             JOIN land l2 ON n1.LNR2 = l2.LNR 
             JOIN kontinent k2 ON l2.KNR = k2.KNR
WHERE k1.Name NOT LIKE k2.Name
~~~

### 6.4.6 Bei welchen Nachbarn von Deutschland wird Deutsch gesprochen?
~~~
SELECT l1.Name AS Land, l2.Name AS Nachbarland, sprache.Name
FROM land l1 JOIN nachbarland n1 ON l1.LNR = n1.LNR1 
JOIN land l2 ON n1.LNR2 = l2.LNR
JOIN gesprochen ON l2.LNR = gesprochen.LNR
JOIN sprache ON gesprochen.SNR = sprache.SNR
WHERE n1.LNR1 LIKE 'D' AND sprache.Name LIKE 'Deutsch'

UNION

SELECT l2.Name AS Land, l1.Name AS Nachbarland, sprache.Name
FROM land l1 JOIN nachbarland n1 ON l1.LNR = n1.LNR1 
JOIN land l2 ON n1.LNR2 = l2.LNR
JOIN gesprochen ON l1.LNR = gesprochen.LNR
JOIN sprache ON gesprochen.SNR = sprache.SNR
WHERE n1.LNR2 LIKE 'D' AND sprache.Name LIKE 'Deutsch'
~~~

### 6.4.7 Welche Nachbarländer sprechen grundsätzlich die gleiche Sprache?
~~~
SELECT l1.Name AS Land1, s1.Name AS Sprache1, l2.name AS Land2, s2.Name AS Sprache2
FROM nachbarland n JOIN land l1 ON n.LNR1 = l1.LNR
JOIN gesprochen g1 ON l1.LNR = g1.LNR
JOIN sprache s1 ON g1.SNR = s1.SNR
JOIN land l2 ON l2.LNR = n.LNR2
JOIN gesprochen g2 ON l2.LNR = g2.LNR
JOIN sprache s2 ON g2.SNR = s2.SNR

WHERE s1.Name LIKE s2.NAME
~~~

# 4.2

## 4.2.2

### 4.2.2.7.4
a. Welcher Benutzer hat ein Bild namens „bus.jpg“ abgespeichert?
~~~
SELECT benutzer.Name, benutzer.Vorname, bild.PNR
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Name LIKE 'bus.jpg'
~~~

b. Welche Benutzerbilder hat Herr Dr. Klöbner schon gespeichert?
~~~
SELECT benutzer.Name, bild.PNR, bild.Name
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE benutzer.Name LIKE '%Klöbner%'
~~~

c. Sortiere alle Landschaftsbilder nach dem Ort des Benutzers, der sie angelegt hat. 
~~~
SELECT benutzer.Name, benutzer.Ort, bild.Kategorie
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Kategorie LIKE 'Landschaft'
ORDER BY benutzer.Ort AND benutzer.Name
~~~

### 4.2.2.7.5
a. Gib die (wenigen) Blogeinträge zusammen mit dem Benutzernamen aus.
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
ORDER BY blog.Erstellt DESC
~~~

b. Welche Blogeinträge hat Herr Dr. Klöbner erstellt?
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
WHERE benutzer.Name LIKE '%Klöbner%'
~~~

c. Mit den Blogeinträgen soll jeweils auch das Benutzerbild des Benutzers ausgegeben werden.
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date, bild.BildNr
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR JOIN bild ON blog.PNR = bild.PNR
~~~

## 4.2.3
### 4.2.3.4.1 Welche Benutzer haben überhaupt bisher Blogeinträge verfasst?
~~~
SELECT DISTINCT benutzer.Name
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
~~~

### 4.2.3.4.2 Wie viele Tage alt sind die jeweiligen Blogeinträge?
~~~
SELECT blog.Erstellt, DATE(NOW()) AS Heute, 
DATEDIFF(NOW(), blog.erstellt) AS Tage
FROM blog
~~~

### 4.2.3.4.3 An welchen Wochentagen wurden überhaupt bisher Blogeinträge verfasst?
~~~
SELECT blog.Erstellt, 
DAYNAME(blog.Erstellt) AS Wochentag
FROM blog
~~~


## 4.2.4
### 4.2.4.3.1 Welchen Gruppen gehört Erwin Lindemann an?
~~~
SELECT benutzer.Name, benutzer.Vorname, gruppe.Name 
  FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR 
WHERE benutzer.Name LIKE 'Lindemann'
AND benutzer.Vorname LIKE 'Erwin'
~~~

### 4.2.4.3.2 Wer gehört alles der Gruppe "Schule ist auch Arbeit" an?
~~~
SELECT benutzer.Name, benutzer.Vorname, gruppe.Name 
  FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR 
WHERE gruppe.Name LIKE 'Schule ist auch Arbeit'
~~~

### 4.2.4.3.3 Welche Benutzer sind der Gruppe „Mens sana in campari soda“ beigetreten und wann?
~~~
SELECT benutzer.Name, benutzer.Vorname, mitglied.Beitritt, gruppe.Name 
  FROM benutzer JOIN mitglied ON benutzer.PNR = mitglied.PNR 
JOIN gruppe ON mitglied.GNR = gruppe.GNR 
WHERE gruppe.Name LIKE 'Mens sana in campari soda'
ORDER BY mitglied.Beitritt
~~~

### 4.2.4.3.4 Die Mitglieder welcher Gruppen haben auch Autobilder gespeichert?
~~~
SELECT DISTINCT gruppe.Name
FROM gruppe JOIN mitglied ON gruppe.GNR = mitglied.GNR
JOIN benutzer ON mitglied.PNR = benutzer.PNR
JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Kategorie LIKE 'Auto'
~~~


## 4.2.5
### 4.2.5.3.1
a. Wie viele Bilder sind pro Kategorie gespeichert?
~~~
SELECT bild.Kategorie, COUNT(bild.Kategorie)
  FROM bild
GROUP BY bild.Kategorie
~~~
b. Sortiere nach der Anzahl absteigend.
~~~
SELECT bild.Kategorie, COUNT(bild.Kategorie)
  FROM bild
GROUP BY bild.Kategorie
ORDER BY COUNT(bild.Kategorie)
~~~
c. Gib nur die Kategorien mit mehr als 5 Bildern aus.
~~~
SELECT bild.Kategorie, COUNT(bild.Kategorie)
  FROM bild
GROUP BY bild.Kategorie
HAVING COUNT(bild.Kategorie)>5
~~~

### 4.2.5.3.2
a. Gib die Anzahl der Benutzer pro Ort aus und sortiere nach der Anzahl absteigend.
~~~
SELECT benutzer.Ort, COUNT(benutzer.Ort)
FROM benutzer
GROUP BY benutzer.ort
ORDER BY COUNT(benutzer.Ort) DESC
~~~
b. Aus welchen Orten kommen mehr als 10 Benutzer?
~~~
SELECT benutzer.Ort, COUNT(benutzer.Ort)
FROM benutzer
GROUP BY benutzer.ort
HAVING COUNT(benutzer.Ort)>10
ORDER BY COUNT(benutzer.Ort) DESC
~~~

### 4.2.5.3.3 Gib pro Benutzer aus, wann der letzte Blogeintrag verfasst wurde
~~~
SELECT benutzer.Name, MAX(blog.Erstellt) AS letzer_Eintrag
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
GROUP BY benutzer.Name
~~~


## 4.2.6
### 4.2.6.6.1 Wen hat der Benutzer mit der E-Mail "lindemannerwin71@elgoog.com" geworben?
~~~
SELECT CONCAT(anwerber.Name,', ', anwerber.Vorname) AS Anwerber,
 CONCAT(angeworben.Name, ', ', angeworben.Vorname) AS Angeworben
FROM benutzer AS anwerber, benutzer AS angeworben
WHERE angeworben.WerberPNR = anwerber.PNR
AND anwerber.Email LIKE 'lindemannerwin71@elgoog.com'
~~~

### 4.2.6.6.2 Wer sind die Freunde von Siegmund Böhmer?
~~~
SELECT freund2.*
  FROM benutzer, freund2
 WHERE benutzer.Name = 'Böhmer' AND benutzer.Vorname = 'Siegmund'
   AND benutzer.PNR = freund2.PNR1
~~~

### 4.2.6.6.3 Wie viele Freunde hat Norbert Hagedorn?
~~~
SELECT COUNT(*)
  FROM benutzer, freund2
 WHERE benutzer.Name = 'Hagedorn' AND benutzer.Vorname = 'Norbert'
   AND benutzer.PNR = freund2.PNR1
~~~

### 4.2.6.6.4 Wie viele Benutzer hat Herr Paul Winkelmann letztendlich geworben
~~~
SELECT COUNT(hierarchie.KindPNR) AS Anzahl
FROM hierarchie JOIN benutzer ON hierarchie.ElternPNR = benutzer.PNR
WHERE benutzer.PNR = (SELECT PNR FROM benutzer WHERE Vorname LIKE 'Paul' AND Name LIKE 'Winkelmann')
~~~
Erweiterung: Gib auch die Anzahl der Benutzer in der jeweiligen Stufe an.
~~~
SELECT COUNT(hierarchie.KindPNR) AS Anzahl, hierarchie.Stufe
FROM hierarchie JOIN benutzer ON hierarchie.ElternPNR = benutzer.PNR
WHERE benutzer.PNR = (SELECT PNR FROM benutzer WHERE Vorname LIKE 'Paul' AND Name LIKE 'Winkelmann')
GROUP BY hierarchie.Stufe
~~~


## 4.2.7
### 4.2.7.3.1 Welche Gruppen haben keinen Initiator?
~~~
SELECT Name, InitiatorPNR
FROM gruppe 
WHERE InitiatorPNR IS NULL
~~~

### 4.2.7.3.2 Gib alle Gruppen mit ihrem Initiator (sofern vorhanden) aus (Gruppenname, Benutzername)!
~~~
SELECT Name, InitiatorPNR
FROM gruppe 
WHERE InitiatorPNR IS NOT NULL
~~~

### 4.2.7.3.3 Gib alle Benutzer aus sowie (sofern vorhanden) die Gruppen, die sie angelegt haben
~~~
SELECT CONCAT(benutzer.Name, ', ', benutzer.Vorname), gruppe.Name
FROM benutzer LEFT JOIN gruppe ON benutzer.PNR = gruppe.InitiatorPNR
ORDER BY benutzer.Name
~~~

### 4.2.7.3.4 Gib alle Benutzer aus sowie die Anzahl der Gruppen, die sie angelegt haben.
~~~
SELECT CONCAT(benutzer.Name, ', ', benutzer.Vorname) AS Benutzer, COUNT(gruppe.GNR) AS Erstellte_Gruppen
FROM benutzer LEFT JOIN gruppe ON benutzer.PNR = gruppe.InitiatorPNR
GROUP BY benutzer.Name
ORDER BY benutzer.Name
~~~

### 4.2.7.3.5 In welchen Gruppen ist der Initiator inzwischen nicht mehr Mitglied?
~~~
SELECT gruppe.Name
FROM gruppe LEFT OUTER JOIN mitglied on gruppe.InitiatorPNR = mitglied.PNR
WHERE mitglied.PNR IS NULL
~~~


# 4.5  Daten-Detektive

## 4.5.1

### 4.5.1.1 Wer heißt alles mit Vornamen "Emma"?
~~~
SELECT Vorname, Name
  FROM person
WHERE Vorname LIKE 'Emma';
~~~

### 4.5.1.2 Welche Haushalte gibt es in Mainz?
~~~
SELECT person.name, person.Vorname, haushalt.HNR, haushalt.Ort
FROM person JOIN haushalt ON person.HNR = haushalt.HNR
WHERE haushalt.ort LIKE 'Mainz'
~~~

### 4.5.1.3 Welche Personen wohnen in Mainz?
~~~
SELECT person.name, person.Vorname, haushalt.HNR, haushalt.Ort
FROM person JOIN haushalt ON person.HNR = haushalt.HNR
WHERE haushalt.ort LIKE 'Mainz'
ORDER BY person.Name
~~~

### 4.5.1.4 Wie viele Haushalte gibt es in der Beispieldatenbank jeweils in einem Ort?
~~~
SELECT COUNT(HNR), Ort
FROM haushalt
GROUP BY Ort
~~~

### 4.5.1.5 Wie viele Personen wohnen jeweils einem Ort?
~~~
SELECT COUNT(person.PNR), haushalt.Ort
FROM haushalt JOIN person ON person.HNR = haushalt.HNR
GROUP BY haushalt.Ort
~~~


## 4.5.2 

### 4.5.2.1 Welche Artikel haben einen Nährwert über 1000 kJ?
~~~
SELECT Name, Naehrwert
FROM artikel
WHERE Naehrwert > 1000
~~~

### 4.5.2.2 Welche Artikel kommen von einem deutschen Hersteller
~~~
SELECT Name AS Artikel, EAN
FROM artikel
WHERE EAN LIKE '40%' 
OR EAN LIKE '41%' 
OR EAN LIKE '42%' 
OR EAN LIKE '43%' 
OR EAN LIKE '44%'
~~~

### 4.5.2.3 Welche Zahlkarten wurden vom 1. bis 4. April 2021 eingesetzt? Hilfe 
~~~
SELECT DISTINCT k.ZNR
FROM kauf k 
WHERE k.Jahr LIKE '2021' 
AND k.Monat LIKE '4'
AND (k.Tag LIKE '1'
OR   k.Tag LIKE '2'
OR   k.Tag LIKE '3'
OR   k.Tag LIKE '4')
~~~

### 4.5.2.4 Wem gehören diese Karten jeweils
~~~
SELECT DISTINCT k.ZNR, karte.Familienname
FROM kauf k JOIN karte ON k.ZNR = karte.ZNR
WHERE k.Jahr LIKE '2021' 
AND k.Monat LIKE '4'
AND (k.Tag LIKE '1'
OR   k.Tag LIKE '2'
OR   k.Tag LIKE '3'
OR   k.Tag LIKE '4')

~~~

### 4.5.2.5 Was hat "Gernot Christ" im April 2021 alles eingekauft? Hilfe 
~~~
SELECT artikel.Name, karte.Familienname, karte.Vorname
FROM artikel JOIN belegzeile ON artikel.EAN = belegzeile.EAN
JOIN kauf ON belegzeile.KAUFNR = kauf.KAUFNR
JOIN karte ON kauf.ZNR = karte.ZNR 
WHERE karte.Familienname LIKE 'Christ'
AND karte.Vorname LIKE 'Gernot'
AND kauf.Jahr LIKE '2021'
AND kauf.Monat LIKE '4'
~~~

### 4.5.2.6... und wie viel von jedem Artikel jeweils?
~~~
SELECT artikel.Name, COUNT(artikel.Name) AS Anzahl,
       karte.Familienname, karte.Vorname
FROM artikel 
JOIN belegzeile ON artikel.EAN = belegzeile.EAN
JOIN kauf ON belegzeile.KAUFNR = kauf.KAUFNR
JOIN karte ON kauf.ZNR = karte.ZNR 

WHERE karte.Familienname LIKE 'Christ'
AND karte.Vorname LIKE 'Gernot'
AND kauf.Jahr LIKE '2021'
AND kauf.Monat LIKE '4'

GROUP BY artikel.Name
ORDER BY COUNT(artikel.Name)
~~~

# 4.5
##4.5.3
~~~
1.)
SELECT * 
  FROM artikel
WHERE Name LIKE '%schokolade%'

2.)
SELECT COUNT(*) AS Anzahl, k.Monat, k.Jahr, a.Name
  FROM kauf k, belegzeile b, artikel a
 WHERE k.KAUFNR = b.KAUFNR
   AND a.EAN = b.EAN
   AND Partner = 'CDK-Markt'
   AND k.jahr   = 2020
   AND b.EAN    = '4000417026002'
GROUP BY k.Monat
ORDER BY k.Monat
~~~

##4.5.4
~~~
1.)
SELECT z_karte.ZNR, m_person.PNR, m_person.Name, m_person.Vorname
  FROM z_karte, m_person 
WHERE z_karte.Familienname = m_person.Name 
AND   z_karte.Vorname = m_person.Vorname

2.)
SELECT z_karte.ZNR, m_person.PNR, m_person.Name, m_person.Vorname
  FROM z_karte, m_person 
WHERE z_karte.Familienname = m_person.Name 
AND   z_karte.Vorname = m_person.Vorname
AND   z_karte.GebDatum= m_person.GebDat
AND   z_karte.Mail= m_person.Email
~~~

##4.5.5
~~~
1.)
SELECT znrpnr.*
  FROM znrpnr JOIN m_person ON znrpnr. PNR = m_person.PNR

WHERE m_person.Vorname LIKE 'Carlo'
AND m_person.Name LIKE 'Winkelmann'

2.)
SELECT m_person.Name, z_kauf.Partner,
CONCAT(z_kauf.Tag, '.', z_kauf.Monat, '.', z_kauf.Jahr) AS Date
  FROM m_person JOIN znrpnr ON m_person.PNR = znrpnr.PNR
  JOIN z_karte ON znrpnr.ZNR = z_karte.ZNR 
  JOIN z_kauf ON z_karte.ZNR= z_kauf.ZNR
WHERE m_person.Vorname LIKE 'Carlo'
AND m_person.Name LIKE 'Winkelmann'
~~~

##4.5.6
~~~
1.)
SELECT DISTINCT p.PNR, p.Name, p.Vorname, 
k.Ort AS Kaufort, h.Ort AS Wohnort
FROM m_haushalt h JOIN m_person p ON h.HNR = p.HNR
JOIN znrpnr z ON p.PNR = z.PNR
JOIN z_kauf k ON z.ZNR = k.ZNR
WHERE h.Ort <> k.Ort

2.)
SELECT COUNT(*) AS Anzahl, p.PNR, p.Name, p.Vorname, 
k.Ort AS Kaufort, h.Ort AS Wohnort
FROM m_haushalt h JOIN m_person p ON h.HNR = p.HNR
JOIN znrpnr z ON p.PNR = z.PNR
JOIN z_kauf k ON z.ZNR = k.ZNR
WHERE h.Ort <> k.Ort
GROUP BY k.Ort
~~~

##4.5.8
~~~
1.)
SELECT k.KAUFNR, SUM(a.Naehrwert) AS "Summe Naehrwert"
  FROM z_kauf k, z_belegzeile b, z_artikel a
 WHERE a.EAN = b.EAN
 AND b.KAUFNR = k.KAUFNR
 GROUP BY k.KAUFNR

2.)
SELECT z.ZNR, z.Familienname, SUM(a.Naehrwert) AS "Summe Naehrwert"
  FROM z_karte z, z_kauf k, z_belegzeile b, z_artikel a
 WHERE a.EAN = b.EAN
 AND b.KAUFNR = k.KAUFNR
 AND k.ZNR = z.ZNR
 AND k.Monat LIKE '4'
 AND k.Jahr LIKE '2021'
 GROUP BY z.ZNR, z.Familienname
 ORDER BY SUM(a.Naehrwert) DESC
~~~

##4.5.9
~~~
SELECT * 
FROM m_person JOIN  m_haushalt ON m_person.HNR = m_haushalt.HNR  
WHERE m_haushalt.HNR IN (7682902, 5645701, 1075001)
~~~