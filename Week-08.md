# Field Notes – Dice Sum Project

### 1. Initial Planning
The goal of the project was to create a dice program that displays five dice on the screen. Each die should generate a random number between 1 and 6. The program should calculate the total sum of all five dice. I made a Roll button so the user could generate a new set of dice whenever they wanted.

### 2. Creating the Dice
I used JavaScript to create the dice dynamically instead of writing each die individually in HTML. I created a function called createDiceFace(value) that builds one dice face. Each dice face contains nine smaller div elements representing possible dot positions. I used conditional statements (`if`) to determine which positions should display black dots depending on the dice value. The `pip` class represents each possible dot, while the `dot` class makes the selected positions appear as black circles.

### 3. Rolling the Dice
I added an event listener to the Roll button. When the button is clicked, the previous dice are removed using `diceContainer.innerHTML = ""`. I used a for loop to generate five dice. Then used Math.random() and Math.floor() to generate random values between 1 and 6. Each generated value is passed into the createDiceFace() function to display the correct dice pattern.

### 4. Calculating the Sum
I created a variable called sum and initially set it to zero. Every time a new dice value is generated, it is added to the sum. After all five dice have been created, the total is displayed using textContent. The sum is displayed underneath the dice in an HTML heading with the ID sum.

### 5. Styling the Dice
I used CSS to style the dice and make them look like actual dice. I used Flexbox and CSS Grid to arrange the dice and their dots. The dice have a white background, black border, rounded corners, and a shadow. I used grid-template-columns and grid-template-rows to create a 3 × 3 grid for the dots. The .pip.dot selector makes the dots appear as black circles.

[github](https://github.com/et2882-stack/front-end-web/tree/main/week_08)