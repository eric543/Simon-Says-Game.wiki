### Eric Liang
### ICEN 150
### 5/8/18
### Simon Says Write Up

# **MY CODE DOES NOT WORK FULLY**
In the project of Simon Says Game, we had to program the Arduino to give a random pattern of three colors. 
The user is then supposed to press the buttons that corresponds to the color that was randomly generated. 
If the user were to get the pattern wrong, the Arduino will blink all the colors and make a sound that means that the pattern the user inputted was incorrect. 
If the user were to get the pattern correct, the Arduino will put the input into an array and compare it to the random generated colors. 
The Arduino will then take the array and copy the same pattern, but this time, it will add an additional random color. 
The game will progressively get harder as the user continues to input correct answers. Each color that is displayed will make a different sound. 

![](qq.PNG)

The code was harder than I expected it to be. I first had to label each button and LED light to a pin on the Arduino. 
I made it so that the buttons are all input pins and the LED lights are all output pins. I set the button pins to pin 2, 3, and 4. 
I set the LED pins to pin 11, 12, 13. I set the buzzer sound to pin 8. 

![](q.PNG)

The random seed line was the random generator that gave the colors in the beginning of the game. When the randomizer picks a number from 1-3, it makes its own unique sound. 
In the void loop statement, I made the buttons correspond to the color of the output. 

![](TINKERCAD.PNG)

This is the wiring for the Simon Says Game. As explained earlier about the code, all the buttons and LEDs are connected to different pins on the Arduino. 
The speaker is connected to at the bottom so different sounds could made when the lights turn on or when the user inputs the wrong answer. 

![](TINKERCADBLINK.PNG)

This is how TinkerCad looks like when the LED lights show. Some of the advantages of using TinkerCad is that they allow you to build everything before you go wiring it on the 
Arduino. They also allow you to debug your code to make sure that nothing is wrong with it. 

![](FRITZING.PNG)

In the schematic diagram made in Frizting.org, this is the full schematic diagram of the design with the breadboard and Arduino made for the project. 
In total, I used three LEDs, three buttons, three resistors of 330?, three resistors of 10K?, and a speaker. Frizting is a unique application that you can download. 
It is similar to TinkerCad but different in a lot of ways. With Frizting, you can do schematic diagrams of your wiring, breadboard, and Arduino. 
You can also see if your wiring is bad from the schematic diagram that they provide in the application. If you were to miss a wire for a button, looking at the schematic diagram 
can help you find where exactly the problem is and get it fixed.

![](PARTS.PNG)

While making the project, I didn’t have much problems with the wiring as I did with the code. The wiring from the Arduino to the breadboard was straight forward. 
I mostly followed steps one and two to get the lights working and buttons working. 
My main issue with the coding part was getting the randomizer’s pattern to be recorded into an array. My plan to getting the levels to increment was presented in the code.

![](q.PNG)

I was going to use a nested loop to make the levels harder as the user keeps getting the answers correct. 
The first part of the code was to make the max level 20. The second part was to increment the level by one each time. 
When I tried to store the patterns to an array, I couldn’t get the answer to compare. 
The overall experience of building the game was fun and exciting. I find it interesting that you can turn a bunch of parts into so many different games and functions.
The game was really tough game for me to put together. I think another problem I ran into was the language Arduino uses. I learned Java for the past two semesters. Even though
both C/C++ is similar to Java, I feel like if I knew how to code with C/C++, making the code for the Simon Says Game would have been a lot easier.
