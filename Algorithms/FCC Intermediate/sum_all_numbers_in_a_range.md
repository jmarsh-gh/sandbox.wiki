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

This solution uses the Math.min(), Math.max() and Array.push() to create an array with the range of intergers.

It then uses the Array.reduce() method to sum all the numbers in the range to a single value.