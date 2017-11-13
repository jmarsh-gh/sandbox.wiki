## some()

The some() method iterates each element of an array through a callback function and returns true if at least one element in that array satisfies the provided testing function. It does not modify the original array.

Note that the callback function takes three parameters (currentValue, index, array) like [[forEach()|Array.prototype.forEach()]]. However, it is likely that only currentValue will be used.

The code below checks if any of the names in the array are longer than five characters:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var anyLongNames = sunny.some(function(currentName){
		return currentName.length > 5;
	});

	console.log(anyLongNames);
	//true

```

This can be refactored using an arrow function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	console.log(sunny.some(currentName => currentName.length > 5));
	//true

```

Another example, this time using a reusable function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	function checkName(userName){
		return sunny.some(currentName => currentName === userName);
	};

	console.log(checkName("Mac")); //True
	console.log(checkName("Jim")); //False
```

Note that this is for example purposes only, it would be more appropriate to just use includes() or indexOf()