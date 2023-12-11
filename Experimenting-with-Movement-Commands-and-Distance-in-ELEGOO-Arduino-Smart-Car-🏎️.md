# Experimenting with Movement Commands and Distance in ELEGOO Arduino Smart Car 🏎️

Welcome to the exciting world of programming the ELEGOO Arduino Smart Car! This wiki page is designed for absolute beginners, so buckle up and get ready for a fun journey into the basics of car control. 🚦🎉

## Including the Car Control Library 📚

First things first! To control our little Arduino car, we need to include the Car Control library in our program.

    #include "CarControl.h"

This line tells the Arduino, "Hey, we're ready to take control of this cool car!" 📜

## Setting Up the Car 🛠️

Before we start, we need to set up our car in the code.

    CarControl car(5, 6, 7, 8, 3, 2); // Pins connected to the car's motors

With this line, we're telling Arduino, "Here's our car, and these are the pins it's connected to!" 🎛️

## The Setup Function - Waking Up the Car 🌅

    void setup() {
      car.setup();  // Initialize the car
    }

The `setup()` function is like the car's wake-up call. It gets the car ready for our exciting journey! 🛌➡️🚗

## Experimenting with Move Commands 🚦

Now comes the fun part! Let's experiment with different move commands and see how they affect the distance the car moves.

### Move Forward 🚗💨

    void loop() {
      int speed = 255; // Fastest speed!
      car.moveForward(speed, 2000); // Zoom forward for 2 seconds
      delay(1000); // Wait for 1 second
    }

In this snippet, we're telling the car to move forward at its fastest speed for 2 seconds. Try changing the `speed` and `2000` (duration in milliseconds) to see how it affects the distance!

### Move Backward 🚗🔙

    car.moveBackward(speed, 2000); // Zoom backward for 2 seconds
    delay(1000); // Wait for 1 second

Here, we're doing the opposite! The car moves backward. Play around with the speed and duration here too!

### Turn Left and Right 🚗↩️↪️

    car.turnLeft(speed, 2000); // Turn left
    delay(1000); // Wait for 1 second
  
    car.turnRight(speed, 2000); // Turn right
    delay(1000); // Wait for 1 second

Let's make our car dance! Changing the duration will affect how much the car turns.

### Do a 180! 🚗🔄

    car.turnAround(speed); // Do a 180!
    delay(1000); // Wait for 1 second

Watch as the car spins around! Try different speeds for fun turns.

## Conclusion 🏁

Congratulations! You've just taken your first steps into programming the ELEGOO Arduino Smart Car. By experimenting with different speeds and durations, you'll get a feel for how the car moves. Remember, practice makes perfect, so don't hesitate to try different combinations and see what happens. Happy coding and driving! 🎓🚗💨
