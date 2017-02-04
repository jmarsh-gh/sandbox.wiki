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






