Wir lernen das Gebiet der Regelungstechnik kennen und sehen erste Kinematik-Formeln an der Wandtafel.

Die Kinematik eines Differenzal-Antrieb Roboters kann folgendermassen beschrieben werden.

![A](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D%20%3D%20u)

Ausformuliert bedeutet das: Der Positionsunterschied ![A](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D) vom fahrenden Roboter ist **u**. Beispiel: wenn der Roboter eine Zeit t gefahren ist, dann hat er eine Distanz d zurück gelegt. Diese Distanz d ist nun der Positionsunterschied. Oben in der Formel als u definiert. (der Buchstabe d hat in der Welt von ![A](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D) eine spezielle Bedeutung, deshalb verwenden wir u).

## Steuerungseingaben Geschwindigkeit und Winkel
Um den Roboter zu steuern wählen wir Geschwindigkeit und Winkel als Eingabewerte. Der Roboter soll mit einer definierten Geschwindigkeit ![](https://latex.codecogs.com/gif.latex?v) im Winkel ![](https://latex.codecogs.com/gif.latex?%5Cphi) bewegen. Wir wollen nicht die einzelnen Motoren steuern. Wir steuern die Robotergeschwindigkeit. Die Motoren-Geschwindigkeiten berechnen wir.

## Antriebsmodell via Einheitskreis
Wenn der Roboter gerade aus fährt, sind haben beide Motoren die gleiche Geschwindigkeit. Dreht der Roboter nach links oder rechts, dann wird ein Motor schneller, der andere langsamer. Damit wir die Geschwindigkeiten links und rechts steuern können, benötigen wir ein Modell. Damit legen wir den Zusammenhang zwischen den beiden Motoren mathematisch fest.

Auf dem Einheitskreis ist ein Punkt stets definiert durch seinen Winkel ![](https://latex.codecogs.com/gif.latex?%5Cphi). 
Für die Kinematik ist die Positionsänderung auf einer Fläche x,y relevant.

![](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D%20%3D%20v%20*%20%5Ccos%20%5Cphi)

![](https://latex.codecogs.com/gif.latex?%5Cdot%7By%7D%20%3D%20v%20*%20%5Csin%20%5Cphi)

![](https://latex.codecogs.com/gif.latex?%5Cdot%7B%5Cphi%7D%20%3D%20%5Comega)

## Kinematik Formel
Im Lehrbuch gibt es die Formel vom Differenzial-Antrieb. L und R sind [hier](https://github.com/kantonsschule-glarus/makerspace-robots/wiki/Konstruktion.-Form-Follows-Function.) definiert worden. L ist der Abstand der beiden Räder, R ist der Radius vom Rad.

![](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D%20%3D%20%5Cfrac%7BR%7D%7B2%7D%28v_r%20&plus;%20v_l%29%20%5Ccos%20%5Cphi)

![](https://latex.codecogs.com/gif.latex?%5Cdot%7By%7D%20%3D%20%5Cfrac%7BR%7D%7B2%7D%28v_r%20&plus;%20v_l%29%20%5Csin%20%5Cphi)

![](https://latex.codecogs.com/gif.latex?%5Cdot%7B%5Cphi%7D%20%3D%20%5Cfrac%7BR%7D%7BL%7D%28v_r%20-%20v_l%29)

## Resultierende Antriebsformel (mathematisch)
Da ![](https://latex.codecogs.com/gif.latex?%5Cdot%7Bx%7D), ![](https://latex.codecogs.com/gif.latex?%5Cdot%7By%7D) und ![](https://latex.codecogs.com/gif.latex?%5Cdot%7B%5Cphi%7D) aus dem Antriebsmodell und der Kinematik-Formeln das gleiche bedeuten, werden die Formeln nun gleich gesetzt.

![](https://latex.codecogs.com/gif.latex?v%20%3D%20%5Cfrac%7BR%7D%7B2%7D%28v_r%20&plus;%20v_l%29%20%5CRightarrow%20%5Cfrac%7B2v%7D%7BR%7D%20%3D%20v_r%20&plus;%20v_l)

![](https://latex.codecogs.com/gif.latex?%5Comega%20%3D%20%5Cfrac%7BR%7D%7BL%7D%28v_r%20-%20v_l%29%20%5CRightarrow%20%5Cfrac%7B%5Comega%20L%7D%7BR%7D%20%3D%20v_r%20-%20v_l)

Damit erhalten wir die Geschwindigkeiten für den Motor links ![](https://latex.codecogs.com/gif.latex?v_l) und rechts ![](https://latex.codecogs.com/gif.latex?v_r).

![](https://latex.codecogs.com/gif.latex?v_r%20%3D%20%5Cfrac%7B2v%20&plus;%20%5Comega%20L%7D%7B2R%7D)

![](https://latex.codecogs.com/gif.latex?v_l%20%3D%20%5Cfrac%7B2v%20-%20%5Comega%20L%7D%7B2R%7D)

## Resultierende Antriebsformel (als Programm-Code)

	velocityLeftMotor = (2.0 * velocity - omega * L)/(2.0 * R);
	velocityRightMotor = (2.0 * velocity + omega * L)/(2.0 * R);


![](https://raw.githubusercontent.com/kantonsschule-glarus/makerspace-1718/master/wiki/makerspace-robotik-glarus-wandtafel-4.jpg)