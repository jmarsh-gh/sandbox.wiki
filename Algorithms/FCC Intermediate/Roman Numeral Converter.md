# Roman Numeral Converter

Free Code Camp intermediate algorithms.

Convert the given number into a roman numeral.

All roman numerals answers should be provided in upper-case.

Hint:

	[[http://www.mathsisfun.com/roman-numerals.html|Roman Numerals]]

    Array.prototype.splice()

    Array.prototype.indexOf()

    Array.prototype.join()


## My Solution

```javascript
	var arr = 	[
				["I", "II","III","IV","V","VI","VII","VIII","IX"],
				["X","XX","XXX","XL","L","LX","LXX","LXXX","XC"],
				["C","CC","CCC","CD","D","DC","DCC","DCCC","CM"],
				];

	function convertToRoman(num){
		var numeralsArr = [];
		num = num.toString();
			if(num.length > 3){
				var holder = num.slice(0, num.length - 3);
				for(var i = 1; i <= holder; i++){
					numeralsArr.push("M");
				}
				num = num.slice(holder.length);
			}; 
			for(var x = num.length; x > 0; x--){
				numeralsArr.push(arr[x-1][num[0]-1]);
				num = num.slice(1);
			}
			return numeralsArr.join("");
	};

	convertToRoman(10543);
```

A procedural solution would be too long because of the conditions that would be needed to account for the "no more that three" rule. 

This rule states that below 1000 (or "M"), you can't have more than three of the same numeral in a row. Four is IV not IIII, five is V not IIIII and nine is IX not VIIII. 

Instead we can use a multi-dimensional array to hold the converstions of the 1s, 10s and 100s. We can then convert each place within the number one at a time, using the place within the number to determine which outer array to pull from. 

The thousands are easier as "M" is the largest numeral, so we just need to push n*"M", with n being the number of thousands.

We can then use the place within the number to be converted and the value at that place to access the outer array and inner array respectively.

```javascript
	var arr = 	[
				["I", "II","III","IV","V","VI","VII","VIII","IX"],
				["X","XX","XXX","XL","L","LX","LXX","LXXX","XC"],
				["C","CC","CCC","CD","D","DC","DCC","DCCC","CM"],
				];
```

For example, the hundreds pull from index two, the tens from index 1 and 0-9 from index 0. So 543 needs to take: 

```javascript
arr[2][4] //D
arr[1][3] //XL
arr[0][2] //III
```

To start the algorithm we need to create an array to push the numerals to. We also need to convert the number to a string.

```javascript
	var numeralsArr = [];
	num = num.toString();
```

The number is converted to a string so that String.slice() can be used on it later. We can still perform mathmatical functions on the number even when it is a string. Next we need to test if there are any thousands and if so, how many "M" to push to numeralsArr.

```javascript
	if(num.length > 3){
		var holder = num.slice(0, num.length - 3);
		for(var i = 1; i <= holder; i++){
			numeralsArr.push("M");
		}
		num = num.slice(holder.length);
	};
```

This tests if num.length is over 3 (so if the number is over 1000), then slices off the number before the last 3 digits, i.e. the number of thousands. This number is assigned to the variable holder. So for example, using 10543, slice() will remove the 10 before 543.

Next, holder is used as the stop condition in a FOR loop which pushes an "M" to numeralsArr each loop. In our example "M" would be pushed 10 times.

Now that the thousands have been converted, we need to prepare num for the next part of the algorithm by removing the thousands and leving a three digit number.

```javascript
	num = num.slice(holder.length);
```

Remember that String.slice() does not change the original string, so when we used it to assign the thousands to holder earlier, num was unchanged. 

We use holder.length as the argument in slice as this is where we want to start the slice (after the thousands), there is no second argument as we want to keep the rest of the string.

```javascript
	for(var x = num.length; x > 0; x--){
		numeralsArr.push(arr[x-1][num[0]-1]);
		num = num.slice(1);
	}
```

This FOR loop goes through numbers < 1000 and accesses arr based on the place and value of the number being tested.

The FOR loop is initialised at num.length and iterates from num.length down to 1. So in a 3 digit number it would loop through 3,2,1 and in a 2 digit number we'd loop through 2,1. This allows us to run code on each place within a number.

```javascript
	numeralsArr.push(arr[x-1][num[0]-1]);
```

To access the correct numeral within arr we use x-1 to access the outer array (0-9, tens, hundreds) and num[0]-1 to access the inner array (array of possible numberals within that place). The -1 on each is to account for 0 based indexing.

So in our example 543, num.length would be 3 and num[0] would be 5. This means that we would push arr[2][4] to numeralsArr which is "D" (500). Before looping again we slice off the first place using:

```javascript
	num = num.slice(1);
```

In the next loop, x has been decremented to 2, num is 43 and num[0] is 4. This time we push arr[1][3] to numeralsArr which is "XL" (40).

Next x has been decremented to 1, num is 3 and num[0] is 3. We push arr[0][2] to numeralsArr which is "III". This time x-- decrements x to 0 so the loop condition fails and the loop ends.

Finally we need to join all the pushed numerals in numeralsArr into a single string using:

```javascript
	return numeralsArr.join("");
```

The "" argument means elements of numeralsArr will be joined with nothing between them. In or example, this would return "MMMMMMMMMMDXLIII"

## WIki Solution

```javascript
	var convertToRoman = function(num) {

  	var decimalValue = [ 1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1 ];
  	var romanNumeral = [ 'M', 'CM', 'D', 'CD', 'C', 'XC', 'L', 'XL', 'X', 'IX', 'V', 'IV', 'I' ];

  	var romanized = '';

  	for (var index = 0; index < decimalValue.length; index++) {
    	while (decimalValue[index] <= num) {
      		romanized += romanNumeral[index];
      		num -= decimalValue[index];
    	}
  	}

  	return romanized;
}
convertToRoman(36);
```

We start off by creating two arrays with default conversion with matching indices. These are called decimalValue and romanNumeral. So decimalValue[0] is 1000 which is "M" which is romanNumeral[0]

We also create an empty string variable, romanized, which will house the final roman number.

Using a FOR loop, we loop through the indicies of the decimalValue array. The while loop inside continues to run as long the value at the current index will fit into num. For example, if the number being tested is > 1000, then:

```javascript
	(decimalValue[index] <= num) // True 
````

Next, the code inside the WHILE loop runs, we add the corresponding roman numeral ("M") using romanNumeral[index] to romanized and decrease num by the decimal equivalent (in this case 1000). 

If num is still > 1000 the WHILE loop will run again adding another "M", otherwise the FOR loop runs again, this time with decimalValue[1] or 900.

Finally, we return the value of romanized.

In our example of 10543, the WHILE loop will run 10 times for decimalValue[0], 1 time for decimalValue[2], 1 time for decimalValue[7], and 3 times for decimalValue[12] resulting in "MMMMMMMMMMDXLIII" as before.
    










