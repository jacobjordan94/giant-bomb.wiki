# Methods
- getLocation(options, callback)
- getLocations(options, callback)

# Examples
**Single Resource**
```javascript
gb.getLocation(
	{
		id: 65,
		fields: ['name', 'first_appeared_in_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(`The planet ${json.results.name} first appeared in ${json.results.first_appeared_in_game.name}`);
		}
	}
);
```
_Outputs:_
```
The planet Earth first appeared in Space Invaders
```

**Multiple Resources**
```javascript
gb.getLocations(
	{
		limit: 5,
		offset: 20,
		fields: ['name', 'first_appeared_in_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(location =>{
				console.log(`${location.name} first appeared in ${location.first_appeared_in_game.name}`);
			});
		}
	}
);	
```
_Outputs:_
```
Outworld first appeared in Mortal Kombat II
Hell first appeared in Satan's Hollow
Heaven first appeared in Ultima IV: Quest of the Avatar
The Citadel first appeared in Mass Effect: Galaxy
The Pit first appeared in Mortal Kombat
```