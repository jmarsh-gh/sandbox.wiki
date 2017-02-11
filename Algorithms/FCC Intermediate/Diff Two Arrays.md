# Diff Two Arrays

Free Code Camp intermediate algorithms.

Compare two arrays and return a new array with any items only found in one of the two given arrays, but not both. In other words, return the symmetric difference of the two arrays.

Hint:

    Comparison Operators

    Array.prototype.slice()

    Array.prototype.filter()

    Array.prototype.indexOf()

    Array.prototype.concat()

## My First Solution

```javascript
	function diffArray(arr1, arr2) {
		function callBack(a){
  			for(var x in arr1){
  				if(arr1[x] == a){
  					return false;
  				} 
  			}
  			return true;
  		}
  		function callBack2(a){
  			for(var x in arr2){
  				if(arr2[x] == a){
  					return false;
  				} 
  			}
  			return true;
  		}  
  
  		var newArr1 = arr2.filter(callBack);
  		var newArr2 = arr1.filter(callBack2);
  		return newArr1.concat(newArr2);
	}

	console.log(diffArray([1, "calf", 3, "piglet"], [7, "filly", 3]));
```

This solution uses the Array.filter() method to find the differences between the two arrays.

Array.filter() feeds each element of an array to a callback function and any element that returns true is pushed to a new array.

For this algorithm, the callback function needs to return true only if the element being compared from the first array is NOT present in the second array.

So to find any elements in arr1 that are not present in arr2, we need to do the following:

```javascript
	function callBack(a){
		for(var x in arr1){
			if(arr1[x] == a){
				return false;
			} 
		}
		return true;
	}
	var newArr1 = arr2.filter(callBack);
```

This runs each element of arr2 through callBack() which in turn compares that element to each element of arr1. If there is a match, callBack() returns false and that element of arr1 is not included in newArr1 (the new "filtered" array).

If none of the elements of arr1 match the element fed to callBack() then it returns true and that element is included in newArr1. So in our example:

```javascript
	diffArray([1, "calf", 3, "piglet"], [7, "filly", 3]);
	//callBack(7) = true
	//callBack("filly") = true
	//callBack(3) = false
	//newArr1 = [7, "filly"]
```

Of course this only tells us which elements of arr2 are not present in arr1. We also need to know which elements of arr1 are not present in arr2.

For now a second callBack function, callBack2(), is used to compare the elements of arr1 to arr2 (this will be refactored later):

```javascript
	function callBack2(a){
		for(var x in arr2){
			if(arr2[x] == a){
				return false;
			} 
		}
		return true;
	}
	var newArr2 = arr1.filter(callBack2);
```

Which in our example returns:

```javascript
	diffArray([1, "calf", 3, "piglet"], [7, "filly", 3]);
	//callBack2(1) = true
	//callBack2("calf") = true
	//callBack2(3) = false
	//callBack2("piglet") = true
	//newArr2 = [1, "calf", "piglet"]
```

Finally we need to join newArr1 with newArr2 to create the final array containing all the differences. To do this, the Array.concat() method is used:

```javascript
	return newArr1.concat(newArr2);
	//returns [7, "filly", 1, "calf", "piglet"]
```

## My Solution Refactored

The above solution has two callback functions. This is useful to demonstrate that each array has to be filtered against the other, but the code isn't DRY.

We need to make the callback function array agnostic; it needs to be able to take an array as an argument rather than use a named array within the code block.

The Array.filter() method can take an optional second argument call thisValue. Note, the first argument is the call back function which itself automatically feeds value, index and array (these do not have to be named when calling, the filter() method does it for you).

The thisValue argument can be called inside the function using "this". Like so:

```javascript
	function callBack(value){
  		for(var x in this){
  			if(this[x] == value){
  				return false;
  			} 
  		}
  		return true;
  	}

  	var newArr1 = arr2.filter(callBack, arr1);
  	var newArr2 = arr1.filter(callBack, arr2);
```

In the first call "this" represents arr1 and it is used in the FOR/IN loop to compare each value of arr1 to the current "value" of arr2 fed to the function by the filter method.

We can remove the variables and call filter() directly in the return statements allong with concat():

```javascript
	function diffArray(arr1, arr2) {
		function callBack(value){
  			for(var x in this){
  				if(this[x] == value){
  					return false;
  				} 
  			}
  			return true;
  		}
  		return arr2.filter(callBack, arr1).concat(arr1.filter(callBack, arr2));
	}
	console.log(diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]));	
```

## Wiki Solution

The basic wiki solution uses a indexOf() in two FOR loops to compare each array. Any element that returns -1 (no index) is pushed to newArr.

```javascript
	function diffArray(arr1, arr2) {
	  var newArr = [];
	  // Looping through arr1 to find elements that do not exist in arr2  
	  for (var i = 0; i < arr1.length; i++) {
	    if (arr2.indexOf(arr1[i]) === -1){
	      // Pushing the unique to arr1 elements to the newArr
	      newArr.push(arr1[i]);
	    }
	  }
	  // Looping through arr2 to find elements that do not exist in arr1
	  for (var j = 0; j < arr2.length; j++) {
	    if (arr1.indexOf(arr2[j]) === -1){
	      // Pushing the unique to arr2 elements to the newArr    
	      newArr.push(arr2[j]);
	    }
	  }

	  return newArr;
	}

	diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]);
```

The advanced solution uses Array.includes() to compare the arrays. The includes() method determines whether an array includes a certain element, returning true or false as appropriate.

```javascript
function diffArray(arr1, arr2) {
    return arr1.filter(el => !arr2.includes(el)).concat(arr2.filter(el => !arr1.includes(el)))
}

diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]);
```

This one liner looks more complicated than it is, the ES6 arrow functions in particular. To break it down:

```javascript
	arr1.filter(el => !arr2.includes(el))
```

The Array.filter() callback function is written directly in the parenthesis. "el" is the argument or value of arr1 being fed to the function by filter(). 

arr2.includes(el) checks "el" against each element of arr2 and returns true if there is a match. We want to keep only the differences, so we need to return true if there is no match, so the ! is used.

To visualise this easier, we can separate out the callback function from the filter() and use thisValue again:

```javascript
	function diffArray(arr1, arr2) {
		function callBack(el){
  			return !this.includes(el);
  		}

	    return arr1.filter(callBack, arr2).concat(arr2.filter(callBack, arr1));
	}

	console.log(diffArray([1, 2, 3, 5], [1, 2, 3, 4, 5]));
```

callBack only returns true when "el" is not included in the array currently represented by "this".

In summary the advanced solution replaces my FOR/IN loop with Array.includes() then writes the callBack function as an arrow function directly in the filter() call. Very nice!




