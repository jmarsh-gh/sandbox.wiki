# Wiki Tips

[[Wiki Home Page|Home]]

https://help.github.com/articles/adding-links-to-wikis/

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#code


    ```javascript
    function cbFunc(value){
	for(var x = 0; x < holdString.length; x++){
		alert(holdString[x]);
		if(value === holdString[x]){
			holdString = holdString.replace(holdString[x],'');
			alert(holdString);
			return true;
		} 
	}
	return false;
    }
    document.write(bool);
    ```



```javascript
function cbFunc(value){
	for(var x = 0; x < holdString.length; x++){
		alert(holdString[x]);
		if(value === holdString[x]){
			holdString = holdString.replace(holdString[x],'');
			alert(holdString);
			return true;
		} 
	}
	return false;
}
document.write(bool); 
```