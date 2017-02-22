# DNA Pairing

Free Code Camp intermediate algorithms.

The DNA strand is missing the pairing element. Take each character, get its pair, and return the results as a 2d array.

Base pairs are a pair of AT and CG. Match the missing element to the provided character.

Return the provided character as the first element in each array.

For example, for the input GCG, return 

```javascript
  [["G", "C"], ["C","G"],["G", "C"]]
```

The character and its pair are paired up in an array, and all the arrays are grouped into one encapsulating array.

```javascript
	
  function pairElement(str) {
    return str;
  }

  pairElement("GCG");

```

Hint:

		  Array.prototype.push()

      String.prototype.split()


## My Solution

```javascript

  function pairElement(str) {
      var arr = [];
      var holder = str.split("");
      for(var x in holder){
        switch(holder[x]){
          case "G": 
            arr.push(["G","C"]);
            break;
          case "C":
            arr.push(["C","G"]);
            break;
          case "A":
            arr.push(["A","T"]);
            break;
          case "T":
            arr.push(["T","A"]);
            break;
        }
      }
      return arr;
  }

  console.log(pairElement("GCG"));

```