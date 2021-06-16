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
