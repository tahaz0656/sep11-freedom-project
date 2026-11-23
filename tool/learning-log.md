### 11/25/26

* Watched this whole video https://www.youtube.com/watch?v=93Nd8f9HU8Q by Dev Dreamer basically explainigng the most commonly used properties of math.js.

 1. The Math Property **"PI"**, the **"toFixed(2)"** displays Pi to only 2 decimal places instead of a very long number.

 For example: 
![Pi output showing decimals](../tool/math.js/pi.png)

 2. **Min and Max** are used to identify the highest and lowest numbers in a list of numbers.

For example:
![Min output](../tool/math.js/min.png) ![Max output](../tool/math.js/max.png)

* We can see that lowest number for was 1 so thats why Math.Min gave us ! when we run it and for the high number was 100 and that's why our conole gave us 100 when we used Math.max


 3.   **Math.pow** basically finds the power of 2 numners, the first number being the base and the second number being the exponent.

For example:
![Power output](../tool/math.js/power.png)
* We see here that "Math.Pow" does the math for 6 to the power of 4 which gives us 1296 and we see that in our console.

4. **Math.random** generates a random number and if you use ".toFixed", you can choose where the random number comes from and in my example I made it pick random numners from 1-10.


For example:
![Random output](../tool/math.js/random.png)

### 11/8/26:
#### Learning Log #2
* Today I fixed my code for the calculator to work correctly, make exponents, parantheses multupication work.
* After tinkering with my tool for a long time, I have found two bugs, the exponents - ^, and multiplication - () didn't work because Javascript didn't recognize them. In order to solve this, I used the .replace method which changes certain characters in the equation, for example it turns 3(5) into 3*(5), and 3^3 turns into 3**3 so that Javascript can correctly calculate it. <br>
Code:
```js
<input id="input" oninput="out.value = eval(value.replace(/(\d)\(/g, '$1*(').replace(/\^/g, '**'))">
```  
* Now my basic calculator works correctly, and can intake, and output large amount of values.<br>

Calculator example:
<br>
![Fixed Calculator](../assets/large-value.png)
* Sources used: [Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace).

### 11/22/26:
#### Learning Log #3 (KaTeX)
* Katex is library that can be used to render mathematical expressions in text fortmat.
* It is fast, self-contained, and produces high quality text output for mathetemtical expressions or formulas.
* Symbols and commands usually need double backlashes (//) inside standard Javascript strings so charcaters aren't swallowed.

I learned all this from watching this [Youtube video](https://www.youtube.com/watch?v=LGbGnzKWipI) that is giivng a walkthrough of of hooking up KaTeX.

*Later I tinkered with by seeing if it can actually print of the square root sign like I saw in the video, so I copied some of the code from the video and made a [KaTeX Tinkering File](./KaTeX.html). This basiacally showed me I can create square roots for multiple numbers. For example here is square root of 144, [here](image.png).

To take it a step further I made it compute what the square root of 144 is which is 12. [computing](image-1.png).
How it works:
* Math.sqrt(144) does the actual amth in JavaScript and stores 12 in answer.
* backticks `...` with ${num} and ${answer} push 144 and 12 into the string "\\sqrt{144} = 12".
* katex.renderToString(...) formats that full string so you see the proper radical symbol, 144, =, and 12 together.

So I can basically swap 144 for any number such as 16, 64, 81, 225.






