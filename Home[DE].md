# Willkommen zum gofluentlycalculator wiki!

Mehr Seiten werden bald hinzugefügt, das ist nur das Grundgerüst!

**Auch wenn das Werkzeug eigentlich 'gofluentlycalculator' heißt; wird 'gocalc' als Referenz genutzt.** 
 

***


## Input Format für normale Nutzung:
firstNumber(Space)Operator(Space)secondNumber
eg.: -1507 x 75757

## Input mit Flaggen(funktioniert nur über das command line interface!):
gocalc --o Operator --f firstNumber --s secondNumber
eg.: gocalc --o x --f -1507 --s 75757

## Funktionen:
1. "+" = Addition

2. "-" = Subtraction

3. x = Multi.

4. "*" = Multi.

5. / = Division

6. ^ = Potenz

7. v = Wurzeln; "2 v 4" für die Quadratwurzel von 4; funktioniert nicht nur mit 2; das erste argument kann alles sein(bis auf komplexe Zahlen)

8. a/tan/h = tan and atan and tanh and atanh; die zweite gegebene nummer ist der präzisionspunkt

9. a/sin/h = sin & asin & sinh & asinh; wie bei 8.

10. a/cos/h = cos & acos & cosh & acosh; wie be 8. und 9.

11. log = simpler log.

12. % = prozentanteil einer gegebenen zahl; eg.: 25 % 80 = 20

13. ! = fakultät; die zweite nummer wird mit dem ergebnis multipliziert; aka 5 ! 2 = 240 und 5 ! 0 = 0 zum Beispiel
 
14. round = '0 round 3' rundet das letzte ergebnis mit einer präzision von 3 zum Beispiel; jede andere erste Number als Null wird direkt gerundet

15. help = zeigt die Formatvorlage

16. list = listet alle funktionen

17. exit = schließt das programm

***