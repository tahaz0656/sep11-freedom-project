# Entry 1
##### 11/15/26

## Content 
### My tool:
The tool that I have decided to work on is math.js because  I want to build a math game for all grade levels so that kids can use it to practice their math skills. I chose Math.js specifically because it can create and evaluate  all different types of math like basic elemntary school to high school math like algebra, exponents, and equations.
### How I tinkered with it:
At first, I had explored basic Javscript math fuctions like **Math.PI**, **Math.min()**, **Math.max()**, **Math.pow()**, and **Math.random()** to see what javascript does with numbers, decimals, exponents, and random number generations. After this, I started thinking about how my game will have a caculator for certain types of question so I built a calculator using this following code: 
```
<input id="input"
oninput="out.value = eval(value.replace(/(\d)\(/g, '$1*(').replace(/\^/g, '**'))">

<h1><output id="out">Welcome to my Calculator</output></h1>
```
I ran into a bug where Javascript didn;t recognize **^** for exponents or **()** for multplication. To fix this, I used the **.replace()** method to make those characters into operators that JS could calculate like chnaging **4^4** into 4**4 and **4(5)** into 3*(5).
### What I'm going to make with it:
I am going to build a math game for studnets from elementary schools rhough high school. Players will be able to pick their grade level and diffculty, and get randomized math problems, place to type in their answer, and a calculator depending on the question. Using Math.js, the system will be able to solve different kinds of problems from basic elemntary school addition and multiplication to exponents and advanced algebra.
### Sources
* [Math.js offical website](https://mathjs.org/)
* [Dev Dreamer Javascript Math Video](https://www.youtube.com/watch?v=93Nd8f9HU8Q)
* [Replace method](https://developer.mozilla.org/en-US/docs/Web/JavaScript/
Reference/Global_Objects/String/replace)
* [My Math Tinkering File](../tool/learning-log.md)
## EDP
My current stage in the Engineering Design Process (EDP) is creating the protype because Sham and I finished planning the most promising solution to increasing math proffeciency rates across humanity. That is creating a math game that gives problems to users depending on the grade and dicculty that they select. These problems will be at random so it doesn't get reptitive and we will have an accessible built-in calculator for ceratin types of problems, maybe even desmos.
## Skills
Some skills that I've learned would be communication and time management.

### Communication
Sham and I communicated a lot through out our learning logs making sure that we learn different parts of Math.js so taht we bring different ideas and suggestions to the table when we begin to build our protype. We both discussed questions that we had like the replace method for the calculator we created and what we learned from our learning logs to upodate each other on our tasks.


## Time management
After the school day I go to manage for the girls volleyball team or I am in practice for the boys volleyball team and I usually get home very late and during the winter I swim for the boys swimming team daily which gets me very tired/sleepy when I get back home. This had created a problem because the schoolwork and homeworks are increasing by the day and it is very hard to manage so much homeworks while I get home very late. So, I've learned to manage my time better by doing some of my homework in lunch and not spending so much time playing games when I get home and instead take a mini break and start focusing on completing all of my homework.

[Next](entry02.md)

[Home](../README.md)