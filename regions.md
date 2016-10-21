# Methods
- getRegion(options, callback)
- getRegions(options, callback)

# Examples
**Single Resource**
```javascript
gb.getRegion(
	{
		id: 1
	}, 
	function(error, response, json){
		if(!error  && response.statusCode == 200){
			console.dir(json.results.name);
		}
	}
);
```
_Outputs:_
```
'United States'
```

**Multiple Resources**
```javascript
gb.getRegions(
	{
		fields: ['name']
	}, 
	function(error, response, json){
		if(!error  && response.statusCode == 200){
			console.log('Listing all regions:');
			json.results.forEach(region => {
				console.log('\t' + region.name);
			});
		}
	}
);
```
_Outputs:_
```
Listing all regions:
        United States
        United Kingdom
        Japan
        Australia
```