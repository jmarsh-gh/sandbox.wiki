# Score Keeper Project

This project is part of the Udemy Bootcamp course (Lecture 141) and is meant as an introduction to basic DOM manipulation and events.

See [[DOM Manipulation]] & [[DOM Events]] for an overview of the concepts used in this project.

## User Story

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/score_keeper.png|alt=error]]

* Create a first to n score keeper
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

In preparation for selection and manipulation, each HTML element has been given an appropriate id.

Spans

## Full JS Script

```javascript
var p1Button = document.querySelector("#p1");
var p2Button = document.getElementById("p2");
var resetButton = document.getElementById("reset");
var p1Display = document.querySelector("#p1Display");
var p2Display = document.querySelector("#p2Display");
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

## Updating The Score

The two scores need to be updated whenever either player button is clicked.