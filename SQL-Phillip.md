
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
 
### 6.4.1
~~~
SELECT zufluss.Name AS Zufluss, ziel.Name AS Ziel
  FROM fluss AS ziel, fluss AS zufluss
 WHERE zufluss.ZielFNR = ziel.FNR
   AND zufluss.Name = 'Amper'
~~~

### 6.4.3
~~~
SELECT DISTINCT zufluss.Name AS Zufluss, ziel.Name AS Ziel, land.Name AS Land
  FROM fluss AS ziel, fluss AS zufluss JOIN stadtfluss ON zufluss.FNR = stadtfluss.FNR JOIN ort ON stadtfluss.ONR = ort.ONR JOIN land ON ort.LNR = land.LNR
 WHERE zufluss.ZielFNR = ziel.FNR
   AND ziel.Name = 'Donau'
   AND land.Name LIKE 'Österreich'
~~~


# 4.2

## 4.2.2

### 4.2.2.4
a.
~~~
SELECT benutzer.Name, benutzer.Vorname, bild.PNR
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Name LIKE 'bus.jpg'
~~~

b.
~~~
SELECT benutzer.Name, bild.PNR, bild.Name
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE benutzer.Name LIKE '%Klöbner%'
~~~

c.
~~~
SELECT benutzer.Name, benutzer.Ort, bild.Kategorie
FROM benutzer JOIN bild ON benutzer.PNR = bild.PNR
WHERE bild.Kategorie LIKE 'Landschaft'
ORDER BY benutzer.Ort AND benutzer.Name
~~~

### 4.2.2.5
a.
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
ORDER BY blog.Erstellt DESC
~~~

b.
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
WHERE benutzer.Name LIKE '%Klöbner%'
~~~

c.
~~~
SELECT benutzer.Name, blog.Nachricht, blog.Erstellt AS Date, bild.BildNr
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR JOIN bild ON blog.PNR = bild.PNR
~~~

## 4.2.3
### 4.2.3.1
~~~
SELECT DISTINCT benutzer.Name
FROM benutzer JOIN blog ON benutzer.PNR = blog.PNR
~~~

### 4.2.3.2
~~~
SELECT blog.Erstellt, DATE(NOW()) AS Heute, 
DATEDIFF(NOW(), blog.erstellt) AS Tage
FROM blog
~~~

### 4.2.3.3
~~~
SELECT blog.Erstellt, 
DAYNAME(blog.Erstellt) AS Wochentag
FROM blog
~~~