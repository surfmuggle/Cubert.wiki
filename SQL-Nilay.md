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

Ich wollte die Zweite Aufgabe lösen, in der ich alle Hauptstädte ausgeben sollte die Millionenstädte sind doch kriege immer Fehlermeldungen.

`SELECT land.Name, ort.Einwohner, ort.Name`
  `FROM ort, land`
 `WHERE land.HauptONR > 1000000`
 `ORDER BY ort.Einwohner DESC`

Anfrage fehlgeschlagen: The SELECT would examine more than MAX_JOIN_SIZE rows; check your WHERE and use SET SQL_BIG_SELECTS=1 or SET MAX_JOIN_SIZE=# if the SELECT is okay