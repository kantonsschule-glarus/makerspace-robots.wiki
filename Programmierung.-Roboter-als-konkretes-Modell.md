Das abstrakte Modell wird übersetzt in ein konkretes Modell mittels der Programmiersprache C++. Wir verwenden C++, weil wir Rahmenbedingung R10 berücksichtigen.

Kompletter Code ist [hier abgelegt](https://github.com/kantonsschule-glarus/makerspace-1718/tree/master/lone-wanderer).

Gestartet und getrieben wird der Roboter mittels diesem Arduino Code (aus Datei [lone-wanderer.ino](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/lone-wanderer.ino)):

	#include "Robot.h"
	/**
	 * This is the lone wanderer robot. It's
	 * purpose in life is to wander around.
	 * @autor: nils
	 */
	Robot robot;

	void setup() {
	  Serial.begin(9600);
	  
	  robot.wakeUp();
	}


	void loop() {
	  robot.check();
	  robot.behave();

	  delay(25);
	}


Die Schnittstelle zum Roboter wird in C++ in der Header-Datei [Robot.h](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Robot.h) deklariert: 

	#include "Drive.h"

	#ifndef Robot_h
	#define Robot_h

	/*
	 * This is the interface of the robot
	 */
	class Robot {
	  public:
		Robot();
		void wakeUp();
		/**
		 * Checks the sensors and save sensor-data
		 */
		void check();
		/**
		 * Behave upon sensor data
		 */
		void behave();
		
	  private:
		int awakeIndicatorPin;
		Drive drive;
	};

	#endif



Die Schnittstelle oben wird in der Datei [Robot.cpp](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Robot.cpp) implementiert: 

	#include "Arduino.h"
	#include "Robot.h"
	#include "Drive.h"

	Robot::Robot()
	: awakeIndicatorPin(13),
	  drive()
	{
	  pinMode(awakeIndicatorPin, OUTPUT);
	}

	void Robot::wakeUp(){ 
	  Serial.println("Robot waking up..."); 
	  digitalWrite(awakeIndicatorPin, HIGH);
	  drive.forward();
	  delay(1000);
	  drive.backward();
	  delay(1000);
	  Serial.println("Robot awake"); 
	}

	void Robot::check(){
	  Serial.println("Robot check sensors and save data");
	}

	void Robot::behave(){
	  Serial.println("Robot read data and behave normal");
	}

Die Schnittstelle zum Drive in der Datei [Drive.h](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Drive.h):

	#ifndef Drive_h
	#define Drive_h
	/**
	 * The drive coordinates the two motors.
	 * 
	 */
	class Drive {
	  public:
		Drive();
		
		void forward();
		void backward();
		void rotate();
		void stop();
	};

	#endif

Sowie die erste Implementierung davon in der Datei [Drive.cpp](https://github.com/kantonsschule-glarus/makerspace-1718/blob/master/lone-wanderer/Drive.cpp):

	#include "Arduino.h"
	#include "Drive.h"

	Drive::Drive(){}

	void Drive::forward(){
	  Serial.println("forward");
	}

	void Drive::backward(){
	  Serial.println("backward");
	}

	void Drive::rotate(){
	  Serial.println("rotate");
	}

	void Drive::stop(){
	  Serial.println("stop");
	}

