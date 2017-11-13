## filter()

The filter() method executes a filtering callback function on each element of an array. It then returns an array of elements that resolved to true. The original array is not modified.

The filtering function must have a comparison expression that returns true or false.

In the following example, each element of the sunny array is run through the filter callback function. The function determines if the element's length < 4. If it is, the function returns true and that element is added to the shortNames array:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var shortNames = [];

	shortNames = sunny.filter(function(name){
		return name.length < 4;
	});

	console.log(shortNames);
	//[ "Mac", "Dee" ]

```

The above code can be refactored with an arrow function as below:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	var shortNames = sunny.filter(name => name.length < 4)
		
	console.log(shortNames);
	//[ "Mac", "Dee" ]

```

Note that the callback function takes three parameters (currentValue, index, array) like [[forEach()|Array.prototype.forEach()]]. However, it is likely that only currentValue will be used with filter()

The filter() method (and any other method) can be used within functions so that they can be reused. 

For example, the nameContains function below takes a string when it is called. It then uses filter() and indexOf() to check if that string is present in each element of the sunny array. Elements of sunny that contain the string resolve to true and are added to the output array.

Note that indexOf() returns -1 if there is no match, so the callback function uses > -1 for the comparison that is required for the filter() method to work:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	function nameContains(userString){
		return sunny.filter(function(name){
			return name.toLowerCase().indexOf(userString.toLowerCase()) > -1;
		});
	};

	console.log(nameContains("a")); 
	//[ "Charlie", "Mac", "Frank", "Waitress" ]

```

Again, the filter() method's callback function can be refactored using an arrow function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	function nameContains(userString){
		return sunny.filter(name => name.toLowerCase().indexOf(userString.toLowerCase()) > -1);
	};

	console.log(nameContains("a")); 
	//[ "Charlie", "Mac", "Frank", "Waitress" ]

```

