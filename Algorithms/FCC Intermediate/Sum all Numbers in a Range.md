# Sum All Numbers in a Range

Free Code Camp intermediate algorithms.

We'll pass you an array of two numbers. Return the sum of those two numbers and all numbers between them.

The lowest number will not always come first.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

Hint:

    * Math.max()

    * Math.min()

    * Array.prototype.reduce()

## My First Solution

```javascript
function sumAll(arr) {
		//get the range  
		var min = Math.min(arr[0], arr[1]);
		var max = Math.max(arr[0], arr[1]);
		var myArr = [];

		for(var x = max; x >= min; x--){
			myArr.push(x);
		}

		//reduce/sum the range
		function callBackSum(a,b){
			return a + b;  
		}
		return myArr.reduce(callBackSum);
	}

	console.log(sumAll([1, 4]));
```

This solution uses the Math.min(), Math.max() and Array.push() methods to create an array with the range of intergers.

It then uses the Array.reduce() method to sum all the numbers in the range to a single value. Array.reduce() uses a callback function to work through an array and perform calculations on the elements. The call back function can take multiple arguments.

The first two arguments are running total and current value. By returning a + b, we are adding each element of the array to the running total. This creates a sum of all the numbers in the array.

##Refactoring My First Solution

In the first solution we used bracket notation when calculating the max and min. This is because Math.max() and Math.min() cannot directly take an array. They can however accept an array when using the spread operator (...) 

Like this;

```javascript
	var min = Math.min(...arr);
	var max = Math.max(...arr);
```

Next, the callback function can be written directly as an argument when Array.reduce() is called.

Using an ES6 arrow function;

```javascript
	return myArr.reduce((a,b) => a + b);
```

The final refactored solution looks like this;

```javascript
	function sumAll(arr) {
		var min = Math.min(...arr);
		var max = Math.max(...arr);
		var myArr = [];
		for(var x = max; x >= min; x--){
			myArr.push(x);
		}
		return myArr.reduce((a,b) => a + b);
	}
	console.log(sumAll([1, 4]));
```

## Recursive Solution

```javascript
	function sumAll(arr) {
  		arr.sort((a,b) => a - b); 
		if(arr[1] == arr[0]){
			return arr[0];
		}
		return arr[1] + sumAll([arr[0], arr[1]-1]); 
	}
	console.log(sumAll([4, 1]));
```

This solution uses recursion to sum the range. 

The Array.sort() method is used to put arr into numerical order. By default Array.sort() orders the results by value of the first digit/character (sorts alphabetically). A compare function modifies the comparison, returning a-b sorts numbers ascending (see FCC Basic - Return Largest Numbers in Array).

The recursive case repeatedly calls sumAll() with the highest number in the array decremented by 1. It adds the result of the recursive call to the current highest number in the array. In the example above, sumAll is called with the following arrays:

[[https://github.com/jmarsh-gh/sandbox/blob/master/img/range_stack.png|alt=error]]

The base case compares max to min until they are equal, at which point it returns the min and the function call ends.

The stack looks like this:

sumAll([1,4]) =

4 + sumAll([1,3]) =

4 + 3 + sumAll([1,2]) = 

4 + 3 + 2 + sumAll([1,1]) = 

4 + 3 + 2 + 1 = 10

## Wiki Solution

```javascript
	function sumAll(arr) {
		var sum = 0;
		for (var i = Math.min(...arr); i <= Math.max(...arr); i++){
			sum += i;
		}
		return sum;
	}
	console.log(sumAll([1, 4]));
```

This solution uses a FOR loop to add each integer of the range together. 

The increment variable is initialised as the min value of arr (using the spread operator discussed above).

The test condition is set to the max value of arr. 

Each loop the current value of i is added to sum until Math.max(...arr) is reached. Remember that sum += i is the same as sum = sum + i.
