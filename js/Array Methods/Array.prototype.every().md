## every()

The every() method iterates each element of an array through a callback function and returns true if every element in that array satisfies the provided testing function. It does not modify the original array.

Note that the callback function takes three parameters (currentValue, index, array) like [[forEach()|Array.prototype.forEach()]]. However, it is likely that only currentValue will be used.

The code below checks if all the names in the array are longer than five characters:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var allLongNames = sunny.every(function(currentName){
		return currentName.length > 5;
	});

	console.log(allLongNames);
	//false

```

This can be refactored using an arrow function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	console.log(sunny.every(currentName => currentName.length > 5));
	//false

```

