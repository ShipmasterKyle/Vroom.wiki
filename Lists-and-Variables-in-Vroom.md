Hopefully you've read up on the basics of how Scratch stores projects. Now, it's time to dive into how Vroom takes this and converts it into usable JS!

Starting off, we have data; lists and variables. To wrap your head around this, you need to learn a little thing called **object oriented programming**. 

## OOP

In JS, you can create classes, which can have some variables in them. Take this example;

`const Car = {` 

    `maxSpeed = 100,`

    `yearOfProd = 1978`

`};`

We've created a class called 'Car' with two variables; maxSpeed and yearOfProd. Now say we're in a different file. We can create an object based on this class like so;

`let myCar = Object.create(Car);`

myCar is now an object; it's an instance of the Car class. We can now change the values of the variables, and they'll update *locally*. *Locally*. That's the key word here. Say if we change maxSpeed in myCar to 200, and then we do this;

`let briansCar = Object.create(Car);`

`console.log(briansCar.maxSpeed);`

If we run this, we'll *still get 100.* This is why OOP is so powerful; we don't need to constantly create variables. We can declare them once, then have many different instances of an object running at once, while only having code affect *one*. Now, back to Vroom.

## Data in Vroom

Vroom uses objects to represent lists and variables. Each variable in Scratch is an instance of the main variable class, and each list is an instance of the main list class. They work exactly as demonstrated in the above example, only with *lots* more attributes than just 2. Here's every attribute they have;

### List of attributes; `variable` class
* visible - Boolean. Defaults to true. Decides if the stage monitor is rendered.
* type - Number. Defaults to 0. 0 is a regular stage monitor, 1 is a large stage monitor and 2 is a slider.
* xPos - Number. Defaults to 0. X position of the stage monitor.
* yPos - Number. Defaults to 0. Y position of the stage monitor.
* sliderPos - Number. Defaults to 250. Position of the slider's visual slider component, where 0 is the left and the maximum number is the right.
* sliderMin - Number. Defaults to 0. Minimum position of the slider's visual slider component.
* sliderMax - Number. Defaults to 500. Maximum position of the slider's visual slider component.
* value - String. Defaults to the empty value. The value of the variable.

### `list` class
* visible - Boolean. Defaults to true. Decides if the stage monitor is rendered.
* xPos - Number. Defaults to 0. X position of the stage monitor.
* yPos - Number. Defaults to 0. Y position of the stage monitor.
* value - List. Defaults to the empty value. The values of the list.