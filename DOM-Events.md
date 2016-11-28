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

## Related Pages

[[https://developer.mozilla.org/en-US/docs/Web/Events|MDN Events Reference]]

[[Score_Keeper]]




