[[DOM Manipulation]]

# Dom Events

The basic concept behind DOM Events is to select an element, then add an event listener.

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/listen_syntax.png|alt=error]]

The callback function only runs when the selected button is clicked.

It is important to remember to first select the element to be manipulated, before running the event listener.

	```javascript
	var h1 = document.querySelector("h1"); 
	h1.addEventListener("click", function(){
		h1.style.background = "orange";
	});
	```

In this example, the click event listener is added to the first h1 element on the page. When this h1 element is clicked, its background turns orange.

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/h1_orange.png|alt=error]]

Named functions can be used in place on anonymous functions when using event listeners. The following two examples work exactly the same:

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/anon_func.png|alt=error]]

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/named_func.png|alt=error]]

Note that the parenthesis are not included on the named function. This is because we need the value of the function itself to the click listener, not the outcome of running the function.

Normally it is best practice to use anonymous functions, however named functions are useful when the code is re-usable elsewhere.


