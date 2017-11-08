Der Lösungsentwurf zeigt folgende Hierarchie:

* MeinRoboter. Verantwortung: Roboter Hardware initialisieren und Roboter Logik starten. Kollaborator: Robot.
* * Robot. Verantwortung: Definiert das aktuelle Verhalten. Kollaborator: Drive.
* * * Drive. Verantwortung: Koordiniert die beiden Motoren. Kollaborator: Motor.
* * * * Motor (left): Verantwortung: Regelt den linken physikalischen Motor.
* * * * Motor (right): Verantwortung: Regelt den rechten physikalischen Motor.

Diese Hierarchie beschreibt, was in was enthalten ist. Von unten nach oben beschrieben wäre das:
Die beiden Motoren sind enthalten im Drive. Der Drive ist enthalten im Robot. 

Das Funktionsprinzip vom Roboter ist `check-and-behave`. Beim check werden die Sensor-Daten eingelesen und abgespeichert.
Beim `behave` wird das Verhalten ausgeführt in Abhängigkeit der Sensor-Werte. Wenn z.B. der Roboter mit dem Ultraschall Sensor eine Distanz von 100 misst wird das Behavior `wander-around` aktiviert. Wenn die Distanz unter 30 fällt, wird das Behavior `avoid-obstacle` aktiviert. Wenn die Distanz unter 10 fällt, dann wird Behavior `three-point-turn` aktiviert.


_Computational Thinking_: Abstraction. Modellbildung. Wir nehmen konkrete Dinge und finden abstrakte Begriffe dafür. Wir sehen mögliche und unterschiedliche Abstraktions-Richtungen. Wir finden Überbegriffe oder Gemeinsamkeiten. Beispiel: Nils ist ein Mann, ein Mensch, ein Lebewesen, ..., ein Objekt. Frederic ist ein Mann und ein Schüler. Nina ist eine Frau und eine Schülerin. Frederic und Nina sind Schüler - das haben sie gemeinsam - das wäre ein abstrakterer Begriff für die beiden zusammen mit allen anderen Teilnehmern vom Makerspace Robotik. Wir können einen abstrakten Begriff verwenden, um generischer zu sein. Damit werden wir zwar ungenauer, aber wir erreichen mit einem Begriff mehr Personen. Wir reduzieren die Komplexität.

_Computational Thinking_: Abstraction. Patterns. Wir behandeln kurz diese Methodik um vom Problem zur Lösung zu kommen: 
* Konkretes Problem -> Abstraktes Problem -> Abstrakte Lösung -> Konkrete Lösung. 
* Mathe-Beispiel: Konkretes Problem `y = 1/2*(w + q)^2` -> Abstraktes Problem: Binomische Formel `y=(a + b)^2` -> Abstrakte Lösung: `y = a^2 + 2ab + b` -> Konkrete Lösung: `y = 1/2*(w^2 + 2wq + q)`