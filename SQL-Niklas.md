Relationale Datenbanken:
* Nr. 3: `SELECT Name, Einwohner, Hauptstadt FROM land ORDER BY Einwohner DESC`
* Nr. 4: `SELECT Name FROM land WHERE Kontinent like 'Europa'`
* Nr. 5: `SELECT Name, Einwohner FROM land WHERE Einwohner BETWEEN 10 AND 100`
	`ORDER BY Einwohner DESC`
* Nr. 6: 

~~~
SELECT Name FROM ort WHERE Name like '%Arm%' OR '%Bein%'`
	UNION
	SELECT Name FROM land WHERE Name like '%Arm%' OR '%Bein%'
~~~
* Nr. 7: SELECT Name FROM ort WHERE Laenge < 7.7689 AND Land like 'Deutschland'
* Nr. 8: SELECT Name FROM land WHERE Kontinent like 'Asien' OR 'Australien'
Verknüpfung von Daten:
* Nr. 4: `SELECT land.Name, land.Einwohner, kontinent.Name
	FROM land, kontinent
	WHERE kontinent.Name like 'Asien'
	ORDER BY land.Einwohner DESC`
	`SELECT land.Name, land.Flaeche FROM land WHERE land.Flaeche > 300000`
* Nr. 5a: `SELECT ort.Name, land.Name, ort.Einwohner FROM ort JOIN land ON ort.LNR=land.LNR WHERE ort.Einwohner > 10000000 ORDER BY ort.Einwohner DESC`
* Nr. 5b: `SELECT ort.Name FROM ort WHERE ort.Einwohner > 1000000`
* Nr. 5c: `SELECT ort.Name, ort.Einwohner, land.Name, kontinent.Name
	FROM ort JOIN land ON ort.LNR=land.LNR
	JOIN kontinent ON land.KNR=kontinent.KNR
	WHERE ort.Einwohner>=1000000
	AND kontinent.Name like 'Europa'
	ORDER BY ort.Einwohner DESC`
* Nr. 5d: `SELECT ort.Name, ort.Einwohner, land.Name, kontinent.Name
	FROM ort JOIN land ON ort.LNR=land.LNR
	JOIN kontinent ON land.KNR=kontinent.KNR
	WHERE ort.Einwohner>=1000000
	AND kontinent.Name like 'Europa'
	ORDER BY ort.Einwohner DESC
	SELECT ort.Name, ort.Einwohner, land.Name, land.Einwohner
	FROM ort JOIN land ON ort.LNR=land.LNR
	WHERE ort.Einwohner>1000000;
	AND land.Einwohner<10
	SELECT ort.Name, land.Name
	FROM land JOIN ort ON land.HauptONR=ort.ONR`
### Soziales Netzwerk - Relationale Datenbanken
* Nr. 2a: `SELECT * FROM benutzer WHERE Ort like 'Speyer'`
* Nr. 2b: `SELECT Name, GebDat FROM benutzer WHERE Ort like 'Mainz'`
### Soziales Netzwerk - Relationale Datenbanken, Übungen
Nr. 3: SELECT Name, Vorname, GebDat FROM benutzer ORDER BY GebDat DESC
Nr. 4: SELECT Name, Email FROM benutzer WHERE Ort like 'Pirmasens'
Nr. 5: SELECT Nutzer, Name FROM bild WHERE Name like 'bus.jpg'
Nr. 6: SELECT Name, Vorname FROM benutzer WHERE Email like '%@oohay.de'
Nr. 7: SELECT Name, Vorname FROM benutzer WHERE Strasse OR HausNr OR Ort IS NULL
Nr. 8: SELECT Name FROM gruppe WHERE Name like '%FCK%' ORDER BY Name DESC
Nr. 9: SELECT Name, Vorname, GebDat FROM benutzer WHERE GebDat < '1980-1-1'

## Soziales Netzwerk - Verknüpfen von Daten
### Soziales Netzwerk - Verknüpfen von Daten, Einstieg

* Nr. 1: SELECT * FROM benutzer WHERE Name like 'Lindemann' AND Ort like 'Bingen am Rhein'
* Nr. 2: SELECT * FROM bild WHERE Nutzer like '%Bülow'- es gibt mehrere Nutzer, die Bülow im Namen haben
* Nr. 3: SELECT * FROM benutzer, bild - Es wird ein cross join hergestellt
* Nr. 4: SELECT * FROM benutzer WHERE PNR=PNR - Identifizierungsproblem

### Soziales Netzwerk - Verknüpfen von Daten, Übungen

* Nr. 4a: SELECT * FROM benutzer, bild WHERE benutzer.PNR=bild.PNR AND bild.Name like 'bus.jpg' - Ernst H.
* Nr. 4b: SELECT * FROM benutzer, bild WHERE benutzer.PNR=bild.PNR AND benutzer.Name like 'Klöbner' - 10 Bilder gespeichert
* Nr. 4c: SELECT benutzer.Ort, bild.Name FROM benutzer, bild WHERE benutzer.PNR=bild.PNR ORDER BY benutzer.Ort
* Nr. 5a: SELECT benutzer.Name, blog.Nachricht FROM benutzer, blog
	WHERE benutzer.PNR=blog.PNR ORDER BY blog.Erstellt DESC
* Nr. 5b: SELECT benutzer.Name, blog.Nachricht FROM benutzer, blog
	WHERE benutzer.PNR=blog.PNR AND benutzer.Name like 'Klöbner' ORDER BY blog.Erstellt DESC
* Nr. 5c: SELECT benutzer.Name, blog.Nachricht, bild.Name, blog.Erstellt
	FROM benutzer, blog, bild
	WHERE benutzer.PNR=blog.PNR AND blog.Erstellt > '2013-4-1'
	ORDER BY blog.Erstellt DESC;

## Soziales Netzwerk - Verbessern der Ausgabe
### Soziales Netzwerk - Verbessern der Ausgabe, Einstieg
* Nr. 1: Namen der Spalten kommen doppelt vor.
* Nr. 2: `SELECT benutzer.Name, benutzer.Vorname, bild.Kategorie, bild.Name FROM benutzer, bild WHERE benutzer.PNR = bild.PNR AND benutzer.Name like 'Klöbner' ORDER BY benutzer.Name` Auch hier kommen Spaltennamen doppelt vor.

### Soziales Netzwerk - Verbessern der Ausgabe, Übungen
* Nr. 1: `SELECT CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Name FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Name`
* Nr. 2: `SELECT benutzer.Name, DATEDIFF(NOW(),blog.Erstellt) AS Tage FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Tage DESC`
* Nr. 3: `SELECT benutzer.Name, DAYNAME(blog.Erstellt) AS Wochentag FROM benutzer, blog WHERE benutzer.PNR=blog.PNR ORDER BY Wochentag DESC`

## Soziales Netzwerk - Beziehungstabellen
### Soziales Netzwerk - Beziehungstabellen, Einstieg
* Nr. 2: Spätestens, wenn Nutzer Mitglied mehrerer Gruppen sind, käme es zu Listeneinträgen.

### Soziales Netzwerk - Beziehungstabellen, Übungen
* Nr. 1: `SELECT benutzer.Name, benutzer.Vorname, gruppe.Name from benutzer, mitglied, gruppe WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND benutzer.Name like 'Lindemann' AND benutzer.Vorname like 'Erwin'`
* Nr. 2: `SELECT gruppe.Name, CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Name FROM benutzer, gruppe, mitglied WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND gruppe.Name like 'Schule ist auch Arbeit'`
* Nr. 3: `SELECT gruppe.Name, CONCAT(benutzer.Vorname,' ',benutzer.Name) AS Name, mitglied.Beitritt FROM benutzer, gruppe, mitglied WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND gruppe.Name like 'Mens sana in campari soda' ORDER BY mitglied.Beitritt ASC`
* Nr. 4: `SELECT gruppe.Name, bild.Kategorie FROM benutzer, bild, mitglied, gruppe WHERE benutzer.PNR=bild.PNR AND benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND bild.Kategorie like 'Auto'`

* zu 4.1.6.4: `SELECT des.Name FROM land AS org, land AS des, nachbarland WHERE org.LNR=nachbarland.LNR1 AND nachbarland.LNR2=des.LNR OR org.LNR=nachbarland.LNR2 AND nachbarland.LNR1=des.LNR AND org.Name='Deutschland'`

## Soziales Netzwerk - Ergebnisse zusammenfassen
### Soziales Netzwerk - Ergebnisse zusammenfassen, Einstieg
* Nr. 1: `SELECT COUNT(*) As Anzahl FROM benutzer WHERE GebDat < '1971-1-1'`
* Nr. 2: `SELECT COUNT(*) As Anzahl FROM benutzer, mitglied, gruppe WHERE benutzer.PNR=mitglied.PNR AND mitglied.GNR=gruppe.GNR AND gruppe.Name like 'DAM - Die Anonymen Mathematiker'` - 51

### Soziales Netzwerk - Ergebnisse zusammenfassen, Übungen
* Nr. 1a: `SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie`
* Nr. 1b: `SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie ORDER BY Anzahl DESC`
* Nr. 1c: `SELECT bild.Kategorie, COUNT(*) As Anzahl FROM benutzer, bild WHERE benutzer.PNR=bild.PNR GROUP BY bild.Kategorie HAVING Anzahl > 5 ORDER BY Anzahl DESC`
* Nr. 2a: `SELECT benutzer.Ort, COUNT(*) AS Anzahl FROM benutzer GROUP BY benutzer.Ort ORDER BY Anzahl DESC`
* Nr. 2b: `SELECT benutzer.Ort, COUNT(*) AS Anzahl FROM benutzer GROUP BY benutzer.Ort HAVING Anzahl > 10 ORDER BY Anzahl DESC`
* Nr. 3: `SELECT CONCAT(benutzer.Vorname,' ',benutzer.Name) AS Name, MAX(blog.Erstellt) FROM benutzer, blog WHERE benutzer.PNR=blog.PNR GROUP BY Name`

## Soziales Netzwerk - Beziehungen innerhalb Tabellen
### Soziales Netzwerk - Beziehungen innerhalb Tabellen, Übungen
* Nr. 1: `SELECT werber.Name, werber.Vorname FROM benutzer AS neuer, benutzer AS werber WHERE neuer.WerberPNR = werber.PNR AND neuer.Email like 'lindemannerwin71@elgoog.com'`
* Nr. 2: `SELECT freund.* FROM benutzer, freund WHERE benutzer.Name like 'Böhmer' AND benutzer.Vorname like 'Siegmund' AND (benutzer.PNR=freund.PNR1 OR benutzer.PNR=freund.PNR2)` ;freund2 view: `SELECT freund2.* FROM freund2, benutzer WHERE benutzer.Name='Böhmer' AND benutzer.Vorname='Siegmund' AND benutzer.PNR=freund2.PNR1`
* Nr. 3: `SELECT COUNT(*) AS AnzahlFreunde FROM benutzer, freund WHERE benutzer.Name like 'Hagedorn' AND benutzer.Vorname like 'Norbert' AND (benutzer.PNR=freund.PNR1 OR benutzer.PNR=freund.PNR2)` ;freund2 view: `SELECT COUNT(*) AS AnzahlFreunde FROM freund2, benutzer WHERE benutzer.Name='Hagedorn' AND benutzer.Vorname='Norbert' AND benutzer.PNR=freund2.PNR1 `
* Nr. 4: `SELECT COUNT(*) AS AnzahlWerber FROM benutzer, hierarchie WHERE benutzer.PNR=hierarchie.ElternPNR AND benutzer.Name='Winkelmann' AND benutzer.Vorname='Paul'`

## Soziales Netzwerk - Fehlende JOIN-Partner
### Soziales Netzwerk - Fehlende JOIN-Partner, Übungen
* Nr. 1+2: `SELECT gruppe.Name, CONCAT(benutzer.Vorname,' ',benutzer.Name) AS Initiator FROM gruppe LEFT OUTER JOIN benutzer ON benutzer.PNR=gruppe.InitiatorPNR`
* Nr. 3: `SELECT gruppe.Name, CONCAT(benutzer.Name,', ',benutzer.Vorname) AS Nutzer FROM benutzer LEFT OUTER JOIN gruppe ON benutzer.PNR=gruppe.InitiatorPNR ORDER BY Nutzer ASC`

## 4.5 Daten-Detektive

### 4.5.5 Erzeugen der Zuordnungstabelle

### Daten-Detektive, Einstieg Melderegister
* Nr. 1: `SELECT * FROM person WHERE Vorname='Emma'`
* Nr. 2: `SELECT * FROM haushalt WHERE Ort='Mainz'`
* Nr. 3: `SELECT * FROM person, haushalt WHERE person.HNR=haushalt.HNR AND haushalt.Ort='Mainz' ORDER BY person.Name ASC`
* Nr. 4: `SELECT haushalt.Ort, COUNT(*) AS Anzahl FROM haushalt GROUP BY haushalt.Ort`
* Nr. 5: `SELECT haushalt.Ort, COUNT(person.PNR) AS Anzahl FROM haushalt, person GROUP BY haushalt.Ort`

### Daten-Detektive, Zahlungsdaten
* Nr. 1: `SELECT * FROM artikel WHERE Naehrwert>1000`
* Nr. 2: `SELECT * FROM artikel WHERE LEFT(EAN,3)>='400' AND LEFT(EAN,3)<'440'`
* Nr. 3: `SELECT DISTINCT karte.ZNR FROM karte, kauf WHERE karte.ZNR=kauf.ZNR AND kauf.Tag<=4 AND kauf.Monat=4 AND kauf.Jahr=2021`
* Nr. 4: `SELECT DISTINCT karte.ZNR, karte.Vorname, karte.Familienname FROM karte, kauf WHERE karte.ZNR=kauf.ZNR AND kauf.Tag<=4 AND kauf.Monat=4 AND kauf.Jahr=2021`
* Nr. 5: `SELECT DISTINCT artikel.Name FROM karte, kauf, belegzeile, artikel WHERE karte.ZNR=kauf.ZNR AND kauf.KAUFNR=belegzeile.KAUFNR AND belegzeile.EAN=artikel.EAN AND karte.Familienname='Christ' AND karte.Vorname='Gernot' AND kauf.Monat=4 AND kauf.Jahr=2021`
* Nr. 6: `SELECT artikel.Name, COUNT(*) AS Anzahl FROM karte, kauf, belegzeile, artikel WHERE karte.ZNR=kauf.ZNR AND kauf.KAUFNR=belegzeile.KAUFNR AND belegzeile.EAN=artikel.EAN AND karte.Familienname='Christ' AND karte.Vorname='Gernot' AND kauf.Monat=4 AND kauf.Jahr=2021 GROUP BY artikel.Name`



### Daten-Detektive, Marketinganalyse
* Nr. 1: `SELECT artikel.Name, kauf.Monat, kauf.Jahr, COUNT(*) AS Anzahl FROM kauf, belegzeile, artikel WHERE kauf.KAUFNR=belegzeile.KAUFNR AND belegzeile.EAN=artikel.EAN AND Partner = 'CDK-Markt' AND kauf.jahr=2020 AND belegzeile.EAN='4000417026002' GROUP BY kauf.Monat`

### Daten-Detektive, Kombinieren der Datenquellen
* Nr. 1: `SELECT * FROM z_karte, m_person WHERE z_karte.Familienname = m_person.Name AND z_karte.Vorname = m_person.Vorname AND z_karte.GebDatum=m_person.GebDat AND z_karte.Mail=m_person.Email`

### Daten-Detektive, Erzeugen der Zuordnungstabelle
* Nr. 1: `SELECT * FROM v_znrpnr, m_person, z_karte WHERE m_person.PNR=v_znrpnr.PNR AND v_znrpnr.ZNR=z_karte.ZNR AND m_person.Name='Winkelmann' AND m_person.Vorname='Carlo'`
* Nr. 2: `SELECT z_kauf.Partner, z_kauf.Tag, z_kauf.Monat, z_kauf.Jahr FROM v_znrpnr, m_person, z_karte, z_kauf WHERE m_person.PNR=v_znrpnr.PNR AND v_znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND m_person.Name='Winkelmann' AND m_person.Vorname='Carlo'`

### Daten-Detektive, Auswertung - Wohnort
* Nr. 2: `SELECT * FROM m_haushalt, m_person, znrpnr, z_karte, z_kauf WHERE m_haushalt.HNR=m_person.HNR AND m_person.PNR=znrpnr.PNR AND znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND m_haushalt.Ort=z_kauf.Ort`
* Nr. 3: `SELECT COUNT(*) AS Anzahl, m_person.PNR, m_person.Name, m_person.Vorname, z_kauf.Ort AS Kaufort, m_haushalt.Ort FROM m_haushalt, m_person, znrpnr, z_karte, z_kauf WHERE m_haushalt.HNR=m_person.HNR AND m_person.PNR=znrpnr.PNR AND znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND m_haushalt.Ort<>z_kauf.Ort GROUP BY z_kauf.Ort`

### Daten-Detektive, Auswertung pro Karte
* Nr. 3.1: `SELECT k.KAUFNR, SUM(a.Naehrwert) AS "Summe Naehrwert" FROM z_kauf k, z_belegzeile b, z_artikel a WHERE k.KAUFNR=b.KAUFNR AND b.EAN=a.EAN GROUP BY k.KAUFNR`
* Nr. 3.2: `SELECT z.ZNR, z.Familienname, SUM(a.Naehrwert) AS "Summe Naehrwert" FROM z_karte z, z_kauf k, z_belegzeile b, z_artikel a WHERE z.ZNR=k.ZNR AND k.KAUFNR=b.KAUFNR AND b.EAN=a.EAN AND k.Monat=4 GROUP BY z.ZNR, z.Familienname ORDER BY SUM(a.Naehrwert) DESC`

### Daten-Detektive, Vergleich mit Haushalt
* Nr. 1: `SELECT * FROM m_person, m_haushalt WHERE m_haushalt.HNR=m_person.HNR AND m_haushalt.HNR IN (7682902, 5645701, 1075001)`

### Daten-Detektive, Weitere Möglichkeiten
* Nr. 1: `SELECT m_haushalt.HNR, z_artikel.Name FROM m_person, m_haushalt, znrpnr, z_karte, z_kauf, z_belegzeile, z_artikel WHERE m_haushalt.HNR=m_person.HNR AND m_person.PNR=znrpnr.PNR AND znrpnr.ZNR=z_karte.ZNR AND z_karte.ZNR=z_kauf.ZNR AND z_kauf.KAUFNR=z_belegzeile.KAUFNR AND z_belegzeile.EAN=z_artikel.EAN AND m_haushalt.HNR IN (6684903, 6695303, 6705902)`