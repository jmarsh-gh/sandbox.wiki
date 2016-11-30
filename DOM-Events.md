[[DOM Manipulation]]

# Dom Events

The basic concept behind DOM Events is to select an element, then add an event listener.

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/listen_syntax.png|alt=error]]

The callback function only runs when the selected button is clicked.

It is important to remember to first select the element to be manipulated before running the event listener.

```javascript
var h1 = document.querySelector("h1"); 
h1.addEventListener("click", function(){
	h1.style.background = "orange";
});
```

In this example, the click event listener is added to the first h1 element on the page. When this h1 element is clicked, its background turns orange.

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/h1_orange.png|alt=error]]

It is also important to remember to put the script (or link to the script document) at the bottom of the HTML body. This is the same principle as jQuery $(document).ready and lets the page load before any scripts are run.

## Named and Anonymous Functions

Named functions can be used in place on anonymous functions when using event listeners. The following two examples have the same outcome:

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/anon_func.png|alt=error]]

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/named_func.png|alt=error]]

Note that the parenthesis are not included when the named function is used as the callback. This is because we need the value of the function itself to be added to the click listener, not the outcome of running the function.

For clarity, it is usually best practice to use anonymous functions, however named functions are useful when the code is re-usable elsewhere.

## Toggle and ClassList

Using DOM Events to toggle classes is a very common and important principle. This can be done by writing the logic manually like so:

```javascript
	var btn = document.querySelector("button");
	var isPurple = false;
	btn.addEventListener("click", function(){
		if(isPurple){
			document.body.style.background = "white";
		} else {
			document.body.style.background = "purple";
		}
		isPurple = !isPurple;
	})
```

Note that `isPurple = !isPurple` sets isPurple to the opposite of its previous boolean value. This is essential for when the button is next clicked.

An easier way to achive the above is to create a predefined CSS class and use the classList and toggle methods:

```javascript
	var btn = document.querySelector("button");
	btn.addEventListener("click", function(){
		document.body.classList.toggle("bgpurple");
	})
```

The predefined CSS class being:

```
	.bgpurple {
		background: purple;
	}
```

You can view the class being toggled live in the Chrome Developer Console.

## Loops

When selecting multiple elements with the same selector a node list of the selected elements is returned. 

To add an event listener to each of the selected elements a "for" loop is used.

```css
.done {
	text-decoration: line-through;
	opacity: 0.5;
}
```
```javascript
var lis = document.querySelectorAll("li");

for(var i = 0; i < lis.length; i++){
	lis[i].addEventListener("click", function(){
		this.classList.toggle("done");
	});
}
```

A click event listener is added to each li element which toggles the predefined .done class. Note that the "this" keyword is used so that only the li that is clicked will be manipulated.

Remember that while the node list is similar to an array, forEach and the other iterative array methods cannot be used.


## The "change" Event Type

The "change" event type is used to listen for any change on a selected element. Rather than waiting for a user click, the code inside the event listener runs whenever a change is detected. This is useful for refreshing elements "live".

Another use is when the selected element has more than one way to interact with it, rather than just click.

```javascript
numInput.addEventListener("change", function(){
	winningScoreDisplay.textContent = this.value;
	winningScore = Number(this.value);
	reset();
});
```

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/num_input.png|alt=error]]

This event listener is used in the scorekeeper application to update the winning score that players play to. The input field has increment buttons that can be clicked and a text field that users can type in manually.

## The "mouseover" & "mouseout" Event Types

The "mouseover" and "mouseout" event types are used to create hover events when the user hovers over an element and when they stop hovering respectively.

They are used as the type paramter of the event listener in the same way as "click" and "change".

```css
.selected {
	color: green;
}
```
```javascript
var lis = document.querySelectorAll("li");

for(var i = 0; i < lis.length; i++){
	lis[i].addEventListener("mouseover", function(){
		this.classList.add("selected");
	});

	lis[i].addEventListener("mouseout", function(){
		this.classList.remove("selected");
	});
}
```

As described before, a "for" loop is used to add event listeners to all selected li elements. The first listener adds the predefined class .selected when the user hovers over a li element. The second listener removes the .selected class when the user stops hovering over a li element. 

The "this" keyword is used so that only the li element being moused over will be manipulated.

As always it is best practice to create separate CSS classes to be used when manipulating elements rather than changing the styles within the js.



## Related Pages

[[MDN Events Reference|https://developer.mozilla.org/en-US/docs/Web/Events]]

[[Score_Keeper]]




