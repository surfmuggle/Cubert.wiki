###  4.3.1 
###  Aufgabe 1:
`SELECT land.Name, ort.Einwohner, ort.Name`
  `FROM ort, land`
 `WHERE land.HauptONR = ort.ONR`
 `ORDER BY ort.Einwohner DESC`
* Was gibt der SQL-Befehl aus?
 Der Befehl gibt den Namen des Landes, die Einwohnerzahl und die Hauptstadt aus.
* Welches Problem gibt es mit den Spaltenüberschriften?
 Das Problem bei der Überschrift liegt hierbei, dass für Das Land und die Hauptstadt die Überschrift "Name" verwendet wird.

## Aufgabe 2
Ich wollte die Zweite Aufgabe lösen, in der ich alle Hauptstädte ausgeben sollte die Millionenstädte sind doch kriege immer Fehlermeldungen.

---
SELECT land.Name, ort.Einwohner, ort.Name FROM ort, land
WHERE land.HauptONR > 1000000
ORDER BY ort.Einwohner DESC
---

Anfrage fehlgeschlagen: The SELECT would examine more than MAX_JOIN_SIZE rows; check your WHERE and use SET SQL_BIG_SELECTS=1 or SET MAX_JOIN_SIZE=# if the SELECT is okay

`*  SELECT ort.Name, land.Name, ort.Einwohner FROM ort JOIN land ON ort.LNR=land.LNR `
`* WHERE ort.Einwohner > 10000000 ORDER BY ort.Einwohner DESC;`

`*  SELECT ort.Name, ort.Einwohner, land.Name, kontinent.name FROM ort JOIN land ON ort.LNR=land.LNR JOIN kontinent ON land.KNR = kontinent.KNR `
`* WHERE ort.Einwohner >= 1000000 AND kontinent.name = 'Europa' ORDER BY ort.Einwohner DESC;`

`*  SELECT ort.Name, ort.Einwohner, land.Einwohner FROM ort JOIN land ON ort.LNR = land.LNR WHERE ort.Einwohner > 1000000 AND land.Einwohner < 10;`


1.)
SELECT ort.Name, ort.Breite FROM ort JOIN land ON ort.LNR = land.LNR WHERE Breite > 65 ORDER BY ort.Breite DESC; 

2.)
`SELECT land.Name FROM land JOIN ort ON HauptONR = ONR WHERE ort.Breite < 0; `


``SELECT ort.Name, ort.Breite FROM ort JOIN land ON ort.LNR = land.LNR WHERE Breite > 65 ORDER BY ort.Breite DESC; ``

2 .)
`SELECT fluss.Name FROM fluss`
`JOIN stadtfluss ON fluss.FNR = stadtfluss.FNR`
`JOIN ort ON stadtfluss.ONR = ort.ONR`
`WHERE ort.Name like 'Hann. Münden';`

3 .)
`SELECT ort.Name, stadtfluss.KM FROM ort`
`JOIN stadtfluss ON ort.ONR = stadtfluss.ONR`
`JOIN fluss ON stadtfluss.FNR = fluss.FNR`
`WHERE ort.Landesteil like 'Rheinland-Pfalz' AND fluss.Name like 'Rhein'`
`ORDER BY stadtfluss.KM ASC;`

4 .)
`SELECT DISTINCT land.Name FROM land`
`JOIN ort ON land.LNR = ort.LNR`
`JOIN stadtfluss ON ort.ONR = stadtfluss.ONR`
`JOIN fluss ON stadtfluss.FNR = fluss.FNR`
`WHERE fluss.Name like 'Donau';`

