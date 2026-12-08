# Aufgaben Praktikum 2 - Python
## Einleitung
Du bist Softwaredeveloper für einen Laden der Schrauben verkauft. Es ist eine Software für den Computer im Laden gefordert, die das Personal bei dem Verkauf und der Lagerung der Schrauben unterstützt. Diese Software baust du im folgenden Schritt für Schritt auf.

Speichere deine Antworten als Datei/Dateien nachvollziehbar im Praktikumsordner.
Versuche eigene Lösungen zu entwickeln und online zu recherchieren. (auf Englisch gibt es mehr Suchergebnisse)

Viel Spaß und viel Erfolg!

## Aufgabe 1 - Schrauben klassifizieren
Ein Hersteller klassifiziert Schrauben nach folgendem Schema:
Schrauben mit einem Durchmesser bis zu 3 mm und einer Länge bis zu 20 mm
sind vom Typ1.
Schrauben mit einem Durchmesser von 4 bis 6 mm und einer Länge von 21 bis
30 mm sind vom Typ2.
Schrauben mit einem Durchmesser von 7 bis 20 mm und einer Länge von 31 bis
50 mm sind vom Typ3.

- Schreibe eine Funktion welche den richtigen Schraubentyp ermittelt
- Durchmesser und Länge sollen als ganze Zahlen eingegeben werden können (Funktions-Argumente)
- Rückgabewert soll "Typ1", "Typ2", "Typ3" oder "Unbekannt" sein
- Sollte eine Schraube keiner der oben beschriebenen Kategorien angehören, soll die Meldung „Unbekannt“ ausgegeben werden
- Teste dein Programm für verschiedene Eingaben

Tipp: If-else

[Funktionen (w3schools)](https://www.w3schools.com/python/python_functions.asp)
[Funktionen (geeksforgeeks)](https://www.geeksforgeeks.org/python/python-functions/)

## Aufgabe 2 - Preisliste 

- Lege ein globales Dictionary an, welches jedem Schraubentyp einen Preis zuordnet (Schraubentypen aus Aufgabe 1)
- Die Preise sind frei wählbar

[Dictionaries (docs.python)](https://docs.python.org/3/tutorial/datastructures.html#dictionaries)

## Aufgabe 3 - Preisermittlung

- Schreibe eine Funktion die als Input den Schraubentyp der Aufgabe 1 nimmt (zum Beispiel als String "Typ1", "Typ2", "Typ3" oder "Unbekannt")
- je nach Typ soll der Schraubenpreis mithilfe des Dictionary aus Aufgabe 2 ausgegeben werden

Tipp: Match-case Anweisung

[Match-case (docs.python)](https://docs.python.org/3/tutorial/controlflow.html#tut-match)

## Aufgabe 4 - Einkaufswagen

- Lege eine Liste an, die als "Einkaufswagen" fungiert
- es soll eine Liste aus Tuples sein die folgende Informationen beinhalten: Art der Schraube, Menge, Preis
- Schreibe eine Funktion "in Einkaufswagen legen"
- sie soll den Typ der Schraube und die Menge als Argumente bekommen und das entsprechende Tuple füllen, dieses wird dann an die Liste Einkaufswagen angefügt
- der Preis im Tuple soll mithilfe der bereits vorhandenen Funktion aus Aufgabe 3 gefüllt werden
- Schreibe einen kleinen Testablauf, der drei Schraubentypen "in den Einkaufswagen legt" und gib die Einkaufswagen-Liste aus um die Funktion zu prüfen

[Tuples (w3schools)](https://www.w3schools.com/python/python_tuples.asp)
[Lists (docs.python)](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
[Lists  (w3schools)](https://www.w3schools.com/python/python_lists.asp)

## Aufgabe 5 - Lagerbestand

- Erweitere dein Programm um ein Dictionary welches als Lagerbestand der Schrauben fungiert (z.B. Schraubentyp:Anzahl)
- Fülle das Dictionary mit einem ausgedachten Lagerbestand je Schraube

## Aufgabe 6 - Checkout

- Schreibe eine Funktion die einen Checkout darstellt
- Sie soll die Liste "Einkaufswagen" als Argument bekommen und die Liste Lagerbestand prüfen ob genug Schrauben vorhanden sind
- Die Funktion addiert dann die Preise aus der Einkaufswagenliste zusammen
- Es wird eine Ausgabe gemacht, die über die die Kunden über die Kosten informiert
- Als nächstes wird auf einen Input gewartet, der das gezahlte Geld widerspiegelt
- Die Funktion errechnet die Differenz des gezahlten Geldes und der Gesamtsumme des Warenkorbs und gibt je nach Ergebnis die höhe des Wechselgeldes oder eine neue Prompt mit dem zu zahlenden Geld aus
- Ergänze das Programm außerdem um eine Variable, die die Kasse widerspiegelt. (Bei einem Kauf wird das Geld zu der Kasse addiert)
- Teste die Funktionalität ausgiebig

## Aufgabe 7 - Shop-Software

- Schreibe nun eine Endlosschleife, die über eine Match-case Anweisung verschiedene Aktionen erlaubt. (eine Art Hauptmenü) 
- Einkaufen, Lagerbestand ändern, Preise ändern, Schrauben klassifizieren, Lagerbestand prüfen, etc.
- Beispielhafter Ablauf: 
    - Start der Endlosschleife
    - Ausgabe "Welche Aktion willst du durchführen"
    - Eingabe Aktion
    - Match-case für die auszuführende Aktion
    - je nach Case wird die entsprechende Funktion aufgerufen und abgearbeitet
    - zurück zum Start
- kommen Schrauben zum Lagerbestand hinzu, sollen die Kosten für diese von der aktuellen Kassen-Variable abgezogen werden, werden Schrauben gekauft nimmt der Kassenstand zu

## Aufgabe 8 - Speichern

- Schreibe einen Menüpunkt "Speichern", der die aktuelle Einkaufsliste, Lagerbestandsliste und Preisliste in eine Datei im gleichen Ordner abspeichert.
- Schreibe einen Menüpunkt "Laden", der die gleiche Datei einliest und alle Listen auf den Stand der Datei bringt

[File handling (w3schools)](https://www.w3schools.com/python/python_file_handling.asp)
[File handling (geeksforgeeks)](https://www.geeksforgeeks.org/python/file-handling-python/)
[Writing to file (geeksforgeeks)](https://www.geeksforgeeks.org/python/writing-to-file-in-python/)

## Zusatzaufgabe 

- Schreibe eine Klasse "Shop", die alle Funktionalitäten und erforderlichen Datenstrukturen vereint
- Schreibe eine Testanwendung, die mithilfe dieser Klasse verschiedene Aktionen durchführt oder teste das Programm mithilfe der Klasse und der Hauptmenü-Funktion ausführlich

[Classes (docs.python.org)](https://docs.python.org/3/tutorial/classes.html)
[Classes (w3schools)](https://www.w3schools.com/python/python_classes.asp)