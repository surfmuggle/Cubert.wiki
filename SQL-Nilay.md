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


## Soziales Netzwerk

1): SELECT * FROM benutzer WHERE Name like 'Lindemann' AND WHERE Ort like 'Bingen am Rhein'
2): SELECT * FROM bild WHERE Nutzer like '%Bülow'
* Es wurden mehrere treffer erziehlt mit dem Nachnamen Bülow