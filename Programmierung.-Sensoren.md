Wir lernen den Begriff Sensor kennen und behandeln den Klick-, Infrarot- und Ultraschall Sensor.

## Infrarot Sensor
Wir besprechen das Thema Licht und Lichtspektrum. Finden den Infrarot Bereich im Lichtspektrum und ermitteln die Lichtgeschwindigkeit c (299'792'458m/s). Wir diskutieren das Funktionsprinzip vom IR Sensor. Dieser misst die Laufzeit von einem ausgesendeten Lichtblitzes bis zum "Licht-Echo". Die Laufzeit wird als analoger Volt-Wert zwischen 0V und 5V aus dem Sensor ausgegeben (gelbes Kabel).
Einige Schüler entwickeln zusammen die algebraische Formel, um anhand der Lichtlaufzeit die Distanz d zu berechnen.

![A](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20%5Csmall%20Distanz%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20*%20Lichtgeschwindigkeit%20*%20%5Cfrac%7Bm%7D%7Bs%7D%20*%20Dauer%20*%20s%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20*299792458*%5Cfrac%7Bm%7D%7Bs%7D%20*%20t%20*%20s)

Den IR Sensor setzen wir ein für den Nahbereich um den Roboter zur Detektion von Hindernissen.

## Ultraschall Sensor
Ditto IR Sensor. Schallwellen anstelle Lichtwellen. Wir sprechen über die Longitudinalwelle (Schall) und ihre Verbreitung.
Die Schüler entwickeln die Distanzformel.

![A](https://latex.codecogs.com/gif.latex?Distanz%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20*%20Schallgeschwindigkeit%20*%20%5Cfrac%7Bm%7D%7Bs%7D%20*%20Dauer%20*%20s%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20*343.2*%5Cfrac%7Bm%7D%7Bs%7D%20*%20t%20*%20s)

Mittels Programmierung steuern wir den Sensor. Via Code senden wir einen IR Lichtblitz für 10 Mikrosekunden aus. Danach wartet der Code, bis das Echo als eingehender Puls empfangen wird.

	digitalWrite(triggerPin, HIGH);
	delayMicroseconds(10);
	digitalWrite(triggerPin, LOW);
	long t = pulseIn(echoPin, HIGH);

Die Dauer t entspricht nun der Dauer, zwischen Blitz und Echo.

![A](https://latex.codecogs.com/gif.latex?distance%20%3D%20%5Cfrac%7B343.2%5Cfrac%7Bm%7D%7Bs%7D%20*%20t%20s%7D%7B2%7D)
