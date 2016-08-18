# Methods
- getPlatform(options, callback)
- getPlatforms(options, callback)

# Examples
**Single Resource**
```javascript
gb.getPlatform(
	{
		id: 3,
		fields: ['name', 'original_price']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(`The ${json.results.name} orginally sold for $${json.results.original_price}.`);
		}
	}
);
```
_Outputs:_
```
The Game Boy orginally sold for $179.00.
```

**Multiple Resources**
```javascript
gb.getPlatforms(
	{
		limit: 5,
		offset: 15,
		fields: ['name', 'release_date', 'original_price']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(platform =>{
				console.log(`The ${platform.name} released on ${platform.release_date.split(' ')[0]} and sold for $${platform.original_price}.`);
			});
		}
	}
);	
```
_Outputs:_
```
The PlayStation Portable released on 2005-03-24 and sold for $249.00.
The PlayStation 2 released on 2000-03-04 and sold for $299.00.
The Xbox 360 released on 2005-11-22 and sold for $399.00.
The Nintendo Entertainment System released on 1983-07-15 and sold for $199.00.
The PlayStation released on 1994-12-03 and sold for $299.00.
```