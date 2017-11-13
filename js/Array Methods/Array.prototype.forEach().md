## forEach()

The forEach() array method executes a callback function on each element of an array.

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	sunny.forEach(function(currentElement){
		console.log(currentElement);
	});
	// returns:
	// Dennis  
	// Charlie  
	// Mac  
	// Frank  
	// Dee  
	// Cricket  
	// Waitress
```
</br>
</br>



The callback function can be written using ES6 arrow functions.

```javascript
	sunny.forEach(currentElement => console.log(currentElement));
	// returns:
	// Dennis  
	// Charlie  
	// Mac  
	// Frank  
	// Dee  
	// Cricket  
	// Waitress
```
</br>
</br>



The method does not modify the array upon which it is called and does not return any value (it returns undefined).

The callback function takes three parameters:

currentValue:

    The value of the current element being processed in the array.

index:

    The index of the current element being processed in the array.

array:

    The array that forEach() is being applied to. 

These parameter names are just placeholders and can be changed. However the arguments fed to the callback function will be the same.

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];

	sunny.forEach(function(currentElement, index, array){
		console.log(currentElement + " is at index:" + index + " of", array);
	});

	// returns:
	// Dennis is at index:0 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Charlie is at index:1 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Mac is at index:2 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Frank is at index:3 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Dee is at index:4 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Cricket is at index:5 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ] 
	// Waitress is at index:6 of Array [ "Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress" ]
```
</br>
</br>



Although the original array is not modified, a forEach can be used to run code on each element and push the outcome to other arrays or objects. 

In this example, forEach is being using to push to the first character of each element to the sunnyInitials array:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];
	var sunnyInitials = [];

	sunny.forEach(function(element){
		sunnyInitials.push(element[0]);
	}); 

	console.log(sunnyInitials);
	// [ "D", "C", "M", "F", "D", "C", "W" ]

```
</br>
</br>



Or the same example but using an arrow function:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];
	var sunnyInitials = [];

	sunny.forEach(element => sunnyInitials.push(element[0]));

	console.log(sunnyInitials);
	// [ "D", "C", "M", "F", "D", "C", "W" ]
```
</br>
</br>



This is shorter and easier than doing the same task with a standard for loop:

```javascript
	var sunny = ["Dennis", "Charlie", "Mac", "Frank", "Dee", "Cricket", "Waitress"];
	var sunnyInitials = [];

	for (var i = 0; i < sunny.length; i++) {
		sunnyInitials.push(sunny[i][0]);
	}

	console.log(sunnyInitials);
	// [ "D", "C", "M", "F", "D", "C", "W" ]

```




