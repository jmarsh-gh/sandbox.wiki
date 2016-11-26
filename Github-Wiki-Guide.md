# Wiki Tips

[[Wiki Home Page|Home]]

https://help.github.com/articles/adding-links-to-wikis/

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#code

```
```javascript

```
```

```javascript
function cbFunc(value){
	for(var x = 0; x < holdString.length; x++){
		alert(holdString[x]);
		if(value === holdString[x]){
			//remove holdString[x] from the string so it can only be matched once
			//otherwise an array of the same letter would match repeatedly	
			holdString = holdString.replace(holdString[x],'');
			alert(holdString);
			return true;
		} 
	}
	return false;
}
document.write(bool); 
```