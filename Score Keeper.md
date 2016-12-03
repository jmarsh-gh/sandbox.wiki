# Score Keeper Project

This project is part of the Udemy Bootcamp course (Lecture 141) and is meant as an introduction to basic DOM manipulation and events.

See [[DOM Manipulation]] & [[DOM Events]] for an overview of the concepts used in this project.

## User Story

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/score_keeper.png|alt=error]]

* Create a "first to n" score keeper
* Buttons to add one onto each players score
* When maximum score is reached, player buttons will no longer work
* Reset button
* The maximum score can be adjusted by typing in the input field
* The winning score is highlighted green

## HTML Outline

Before any DOM element selection, manipulation or events can occur, the HTML outline of the page must be created.

```html
<!DOCTYPE html>
<html>
<head>
	<title>Score Keeper</title>
	<link rel="stylesheet" type="text/css" href="scorekeeper.css">
</head>
<body>

<h1><span id="p1Display">0</span> to <span id="p2Display">0</span></h1>
<p>Playing to: <span>5</span></p>

<input type="number">
<button id="p1">Player One</button>
<button id="p2">Player Two</button>
<button id="reset">Reset</button>

<script type="text/javascript" src="scorekeeper.js"></script>

</body>
</html>
```

Notice that the CSS and JS are linked externally. This is best practice when using larger scripts.

`<input type="number">` creates an input field with up & down arrows to choose numbers.

In preparation for selection and manipulation, each HTML element has been given an appropriate id.

When selecting only part of a larger HTML element, use the `<span></span>` element.

The span element allows parts of an element to be wrapped for selection, without changing the layout of the page.

Using a span and an id for each score means one h1 element can be used to create the line on the page, but the individual scores can be selected and manipulated.

```html
<h1><span id="p1Display">0</span> to <span id="p2Display">0</span></h1>
```

The `<span>` inside the `<p>` can be selected using `("parent child")` which will be discussed further below.

Now let's write the code.

## Updating The Score

The two scores need to be updated whenever either player button is clicked. 

The buttons and displayed score need to be selected (see the HTML outline above):

```javascript
var p1Button = document.querySelector("#p1");
var p2Button = document.getElementById("p2");
var p1Display = document.querySelector("#p1Display");
var p2Display = document.querySelector("#p2Display");
```

Note: the p2Button uses getElementById purely for variety and practice.

Once these are selected a click event listener is added to each button. The event listener updates the corresponding score using the textContent property of the Element object. 

```javascript
var p1Score = 0;
var p2Score = 0;

p1Button.addEventListener("click", function(){
	p1Score++;
	p1Display.textContent = p1Score;
});

p2Button.addEventListener("click", function(){
	p2Score++;
	p2Display.textContent = p2Score;
});
```

The score is kept by the p1Score and p2Score variables which are incremented using the ++ operator. Every click increments the respective score by one, before the score displayed on the page is updated using the .textContent.

Currently the scores are incremented as many times as the buttons are clicked. The score buttons need to be disabled when winning score is reached.

## Game Over Man

Set variables for game over and the winning score (functionality to change winning score will be added later).

```javascript
var gameOver = false;
var winningScore = 5;
```

The game over state is given its own boolean variable because it will be used to disable both score buttons once the winning score is reached by either. This saves code as otherwise both scores would have to be compared in both event listeners (see below for alternative) 

To disable both buttons when the winning score is reached, two conditionals are added to the event listener. 

The first `if(!gameOver)` means the code runs only if gameOver is false.

The second `if(p1Score === winningScore)` tests the updated score after it has been incremented. If the winning score has been reached, gameOver is changed to true. 

```javascript
p1Button.addEventListener("click", function(){
	if(!gameOver){
		p1Score++;
		if(p1Score === winningScore){
			gameOver = true;
		}
		p1Display.textContent = p1Score;
	}
});

p2Button.addEventListener("click", function(){
	if(!gameOver){
		p2Score++;
		if(p2Score === winningScore){
			gameOver = true;
		}
		p2Display.textContent = p2Score;
	}
});
```

Alternatively an "AND" statement could be used inside each event listener to compare both scores to the winning score.

```javascript
p1Button.addEventListener("click", function(){
	if(p1Score !== winningScore && p2Score !== winningScore){
		p1Score++;
		p1Display.textContent = p1Score;
	}
}); 
```
This method will not be used because `if(p2Score === winningScore)` will still be needed later to highlight the winning score green. If two conditions are still needed anyway, using the gameOver boolean is much shorter.

## Highlight The Winning Score

Add a predefined CSS class to the winning score once it is reached. 

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/score_keeper.png|alt=error]]

Firstly define the CSS class:

```css
.winner {
	color: green;
}
```

As discussed previously, there is already a condition inside the event listener comparing the newly incremented score against the winning score

```javascript
if(p2Score === winningScore){
	gameOver = true;
}
``` 

To change a score green, use the Element object method `classList.add` to add .winner to the winning score once it is reached:

```javascript
p2Button.addEventListener("click", function(){
	if(!gameOver){
		p2Score++;
		if(p2Score === winningScore){
			p2Display.classList.add("winner");
			gameOver = true;
		}
		p2Display.textContent = p2Score;
	}
});
```

## Reset Button

The reset button needs to achieve the following:
* Revert p1Score and p2Score back to 0
* Revert the displayed scores back to 0
* Remove the .winner class from the winning score
* Revert gameOver to false

Firstly the reset button needs to be selected and an event listener created. Remember the reset button was given the id #reset when the HTML was set-up earlier.

```javascript
var resetButton = document.getElementById("reset");

resetButton.addEventListener("click", function(){
	
});
```

The following code is then added to the event listener to reset everything listed above:

```javascript
resetButton.addEventListener("click", function(){	
	p1Score = 0;
	p2Score = 0;
	p1Display.textContent = 0;
	p2Display.textContent = 0;
	p1Display.classList.remove("winner");
	p2Display.classList.remove("winner");
	gameOver = false;
});
```

## Variable Winning Score

When the user changes the number in the input field, it should update the winning score.

First the input field is selected:

```javascript
var numInput = document.querySelector("input");
```

There is only one input on the page, so no id is required. [type="number"] can be added to the query selector if more specificity is required.

Next an event listener is added to the input field.

```javascript
numInput.addEventListener("change", function(){
	
});
```

Notice that instead of 'click', this time 'change' is used instead. This means that the user can use the buttons or type directly into the input field. If 'click' was used, only the buttons would work.

Next the displayed winning score inside `<p>Playing to: <span>5</span></p>` needs to be selected.

```javascript
var winningScoreDisplay = document.querySelector("p span");
```

As this is the only `<span>` inside a `<p>` it can be selected using the `("parent child")` method. 

Now the text content of winningScoreDisplay and winningScore itself need to be updated whenever the input field is changed. 

```javascript
numInput.addEventListener("change", function(){
	winningScoreDisplay.textContent = numInput.value;
	winningScore = Number(numInput.value);
});
```

The `<input>` element has a property called value which is used to retrieve the user input. It does return a string so `Number()` is used when updating winningScore.

The 'this' keyword can be used inside an event listener to refer to whatever is being listened on. This becomes especially important when using loops to create multiple event listeners so its best to get in the habit. 

The numInput event listener can be refactored slightly.

```javascript
numInput.addEventListener("change", function(){
	winningScoreDisplay.textContent = this.value;
	winningScore = Number(this.value);
});
```

It is bad form to change the winning score mid game, so lets reset to zero whenever the winningScore is changed.

Remember that the reset code is inside the resetButton event listener, so some slight refactoring is required. The move all of the reset code into its own function.

```javascript
function reset(){
	p1Score = 0;
	p2Score = 0;
	p1Display.textContent = 0;
	p2Display.textContent = 0;
	p1Display.classList.remove("winner");
	p2Display.classList.remove("winner");
	gameOver = false;
}
```

Then call the `reset()` function inside the resetButton event listener.

```javascript
resetButton.addEventListener("click", function(){
	reset();
});
```

Now the `reset()` function can be called inside the numInput event listener so that the game is reset whenever the user changes the winning score.

```javascript
numInput.addEventListener("change", function(){
	winningScoreDisplay.textContent = this.value;
	winningScore = Number(this.value);
	reset();
});
```
And now it's finished!

## Full JS

```javascript
var p1Button = document.querySelector("#p1");
var p2Button = document.getElementById("p2");
var p1Display = document.querySelector("#p1Display");
var p2Display = document.querySelector("#p2Display");
var resetButton = document.getElementById("reset");
var numInput = document.querySelector("input");
var winningScoreDisplay = document.querySelector("p span");
var p1Score = 0;
var p2Score = 0;
var gameOver = false;
var winningScore = 5;

p1Button.addEventListener("click", function(){
	if(!gameOver){
		p1Score++;
		if(p1Score === winningScore){
			p1Display.classList.add("winner");
			gameOver = true;
		}
		p1Display.textContent = p1Score;
	}
});

p2Button.addEventListener("click", function(){
	if(!gameOver){
		p2Score++;
		if(p2Score === winningScore){
			p2Display.classList.add("winner");
			gameOver = true;
		}
		p2Display.textContent = p2Score;
	}
});

resetButton.addEventListener("click", function(){
	reset();
});

function reset(){
	p1Score = 0;
	p2Score = 0;
	p1Display.textContent = 0;
	p2Display.textContent = 0;
	p1Display.classList.remove("winner");
	p2Display.classList.remove("winner");
	gameOver = false;
}

numInput.addEventListener("change", function(){
	winningScoreDisplay.textContent = this.value;
	winningScore = Number(this.value);
	reset();
});
```

