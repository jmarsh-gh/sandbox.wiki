# Color Game Project

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/color_game.png|alt=error]]

Codepen here

## Application outline

* A random RGB colour is selected and the number is displayed in the title.
* Coloured squares are displayed on the page. One of them is the correct colour.
* When the user clicks an incorrect square it fades away and a "try again" message appears.
* When the user chooses the correct square a correct message is displayed and the page's theme changes to the relevant colour.
* A new colours button resets the game.
* A hard button creates 6 squares, an easy button creates 3 squares.
* The game resets if the difficulty is changed.
* Page should be responsive.

## Basic HTML, CSS & JS

To set up the basic outline of the page, the following need to be set-up:
* HTML & CSS for 6 basic squares.
* Add 6 colors to the squares.
* Add click listeners to each square.
* Add a title and add a color code to guess.
* Compare color of the clicked square to the picked color.

Note: this is only the basic page outline. Further style will be added and code will be refactored later. For now just make the background of the page grey with the following CSS:

```css
body {
	background-color: #232323;
}
```

# Six Squares

Firstly set-up six identical `<div>` with the class .square. Wrap these in a further `<div>` to allow the whole group to be styled together later. 

```html
	<div id="container">
		<div class="square"></div>
		<div class="square"></div>
		<div class="square"></div>
		<div class="square"></div>
		<div class="square"></div>
		<div class="square"></div>
	</div>
```

Next, add the following CSS make equal sized squares:

```css
.square {
	width: 30%;
	background: purple;
	margin: 1.66%;
	padding-bottom: 30%;
	float: left;
}
```

Float is set to left to allow multiple squares on one row.

The width is set to 30% to allow three squares on one row (not 33% to allow space for a margin).

The margin is set to 1.66% to give each square a defined border.

Padding-bottom creates the actual shape and needs to be the same as width to make a square.


The container `<div>` can be styled to affect the whole group of squares. This sets the width of the squares section to 600px and `margin: 0 auto;` centres it.

```css
#container {
	max-width: 600px;
	margin: 0 auto;
}
```

# Add 6 Colours to the Squares

While setting up the page, six fixed colours will be used. The colours will be randomised later. Create an array of RGB colours:

```javascript
var colors = [
	"rgb(255, 0, 0)",
	"rgb(255, 255, 0)",
	"rgb(0, 255, 0)",
	"rgb(0, 255, 255)",
	"rgb(0, 0, 255)",
	"rgb(255, 0, 255)",
];
```

Before the squares can be manipulated, they must first be selected:

```javascript
var squares = document.querySelectorAll(".square");
```

Once the node list of squares has been selected, a "FOR" loop is used to add colours (from the array) to each of the squares:

```javascript
for(var i = 0; i < squares.length; i++){
	squares[i].style.background = colors[i];
}
```

# Add click listeners to each square

Using the same "FOR" loop used to colour the squares, add a click event listener to each square:

```javascript
for(var i = 0; i < squares.length; i++){
	squares[i].style.background = colors[i];
	squares[i].addEventListener("click", function(){
		//code to run on click
	})
}
```

# Page Title

The page title must include an RGB colour code for the user to guess. 

Pick a colour assigned to one of the squares. For now this will be hardcoded and randomised later:

```javascript
var pickedColor = colors[3];
```

Write the title in HTML and include a span with ID that can be selected and subsequently used to display the picked colour:

```html
<h1>The Great <span id="colorDisplay">RGB</span> Color Game</h1>
```

Add some CSS to make the text white:

```css
h1 {
	color: white;
}
```

Next select the span element using a query selector and overwrite its contents with pickedColor:

```javascript
var colorDisplay = document.querySelector("#colorDisplay");
colorDisplay.textContent = pickedColor;
```

# Compare Colours

The final step in completing the outline is to compare the colour of the user clicked square with the picked colour for the game.

Inside the the click event listener, use the "this" keyword to assign the colour of the clicked square to a variable:

```javascript
squares[i].addEventListener("click", function(){
		var clickedColor = this.style.background;
})
```

Next compare this colour to the picked colour for the round. For now, just alert "correct" or "wrong":

```javascript
squares[i].addEventListener("click", function(){
	//get color of clicked square
	var clickedColor = this.style.background;
	//compare clicked color to pickedColor
	if(clickedColor === pickedColor){
		alert("correct");
	} else {
		alert("wrong");
	}
})
```

The basic page outline is now set-up. The script file should look like this:

```javascript
var colors = [
	"rgb(255, 0, 0)",
	"rgb(255, 255, 0)",
	"rgb(0, 255, 0)",
	"rgb(0, 255, 255)",
	"rgb(0, 0, 255)",
	"rgb(255, 0, 255)",
];
var squares = document.querySelectorAll(".square");
var pickedColor = colors[3];

var colorDisplay = document.querySelector("#colorDisplay");
colorDisplay.textContent = pickedColor;

for(var i = 0; i < squares.length; i++){
	//add initital colors to each square
	squares[i].style.background = colors[i];
	//add click listeners to each square
	squares[i].addEventListener("click", function(){
		//get color of clicked square
		var clickedColor = this.style.background;
		//compare clicked color to pickedColor
		if(clickedColor === pickedColor){
			alert("correct");
		} else {
			alert("wrong");
		}
	})
}
```

The web page should look like this:

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/color_game_outline.png|alt=error]]


## Click Behaviour







## Refactoring the JS