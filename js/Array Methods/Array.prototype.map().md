## map()

The map() method runs each element through a callback function and returns an array of results. The original array is not modified.

Note that the callback function takes three parameters (currentValue, index, array) like [[forEach()|Array.prototype.forEach()]].

The following code uses map() to return an array of each name reversed:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var reverseNames = [];

	reverseNames = sunny.map(function(currentName){
		return currentName.split("").reverse().join("");
	});

	console.log(reverseNames);
	//["sinneD", "eilrahC", "caM", "knarF", "eeD", "tekcirC", "ssertiaW"]

	console.log(sunny);
	//["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"]

```


This can be refactored using an arrow function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var reverseNames = sunny.map(currentName => currentName.split("").reverse().join(""));

	console.log(reverseNames);
	//["sinneD", "eilrahC", "caM", "knarF", "eeD", "tekcirC", "ssertiaW"]

	console.log(sunny);
	//["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"]

```

Below is another example using numbers and this time the map() method is called inside a function:

```javascript
	var numbers = [1, 2, 3, 4, 5];
	var moreNumbers = [6, 7, 8, 9, 10];

	function squareEachNumber(array){
		return array.map(currentNumber => currentNumber * currentNumber);
	};

	console.log(squareEachNumber(numbers));
	// [ 1, 4, 9, 16, 25 ]

	console.log(squareEachNumber(moreNumbers));
	// [ 36, 49, 64, 81, 100 ]

```