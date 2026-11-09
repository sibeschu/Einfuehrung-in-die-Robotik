# Aufgaben Praktikum 2 - Python
Speichere deine Antworten als Datei/Dateien nachvollziehbar im Praktikumsordner.

## Aufgabe 1 - Schrauben klassifizieren
Ein Hersteller klassifiziert Schrauben nach folgendem Schema:
Schrauben mit einem Durchmesser bis zu 3 mm und einer Länge bis zu 20 mm
sind vom Typ1.
Schrauben mit einem Durchmesser von 4 bis 6 mm und einer Länge von 21 bis
30 mm sind vom Typ2.
Schrauben mit einem Durchmesser von 7 bis 20 mm und einer Länge von 31 bis
50 mm sind vom Typ3.

- Schreibe ein Programm welches den richtigen Schraubentyp ermittelt
- Durchmesser und Länge sollen als ganze Zahlen eingegeben werden können
- Sollte eine Schraube keiner der oben beschriebenen Kategorien angehören, soll die Meldung „Unbekannter Schraubentyp“ ausgegeben werden
- Teste dein Programm für verschiedene Eingaben

(Tipp If-else)

## Aufgabe 2 - Preisliste 

- Lege ein Dictionary an, welches jedem Schraubentyp einen Preis zuordnet.

[docs.python](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)

## Aufgabe 3 - Preisermittlung

- Schreibe eine Match-case Anweisung, die als Input den Schraubentyp der Aufgabe 1 nimmt (String)
- je nach "Typ1", "Typ2" oder "Typ3" soll der Schraubenpreis mithilfe des Dictionary aus Aufgabe 2 ausgegeben werden

[docs.python](https://docs.python.org/3/tutorial/controlflow.html#tut-match)

## Aufgabe 4 - Einkaufswagen

- Lege eine Liste an, die als "Einkaufswagen" fungiert
- Schreibe einen kleinen Testablauf, der drei Schraubentypen "kauft"
- beim "kaufen" soll der jeweilige Preis ,über die Match-case Anweisung aus Aufgabe 3 in die Liste eingefügt werden
- Am Ende werden alle Elemente aus der Liste zusammen addiert und die resultierende Gesamtsumme ausgegeben

[docs.python](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
[w3schools](https://www.w3schools.com/python/python_lists.asp)

## Aufgabe 5 - Schraubenpreis

- Schreibe eine Funktion die als Input den Schraubentyp nimmt und mittels der Match-case Anweisung aus Aufgabe 3 den richtigen Schraubenpreis aus dem Dictionary aus Aufgabe 2 ausgibt.
- Schreibe den Beispielablauf so um das die neue Funktion zum Schraubenpreis ermitteln genutzt wird

[w3schools](https://www.w3schools.com/python/python_functions.asp)
[geeksforgeeks](https://www.geeksforgeeks.org/python/python-functions/)

## Aufgabe 6 - Lagerbestand

- Erweitere dein Programm um ein Dictionary welches als Lagerbestand der Schrauben fungiert (z.B. Schraubentyp:Anzahl)
- Fülle das Dictionary mit einem ausgedachten Lagerbestand je Schraube
- Schreibe eine Funktion die einen Einkauf darstellt
- Sie soll als Funktionsargumente den Schraubentyp und die Anzahl der zu kaufenden Schrauben nehmen 
- Es soll dann geprüft werden, ob die jeweilige Schraubensorte noch ausreichend auf Lager ist
- Wenn die Schraubensorte mit ausreichender Anzahl auf Lager ist soll der Bestand entsprechend verringert werden und die resultierende Summe der Liste "Einkaufswagen" hinzugefügt werden
- Teste die Funktion ausführlich

## Aufgabe 7 - Checkout

- Schreibe eine Funktion die einen Checkout darstellt
- Sie soll die Liste "Einkaufswagen" zusammen addieren und die resultierende Summe ausgeben
- Dann wartet die Funktion auf einen Input, der das gezahlte Geld widerspiegelt
- Die Funktion errechnet die Differenz des gezahlten Geldes und der Gesamtsumme des Warenkorbs und gibt je nach Ergebnis die höhe des Wechselgeldes oder eine neue Prompt mit dem zu zahlenden Geld aus