# Methods
- getAccessory(options, callback)
- getAccessories(options, callback)

# Examples
**Single Resource**
```javascript
gb.getAccessory(
	{ 
		id: 81, 
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name);
			console.log(json.results.deck);
		}
	}
);
```
_Outputs:_
```
"Game Boy Player"
"A hardware accessory that attached to the bottom of the GameCube through its high speed parallel port. 
This allowed Game Boy, Game Boy Color, or Game Boy Advance games to be played on a TV with Gamecube 
controllers or a GBA. Also required was the included Game Boy Player Startup disc that went in the 
Gamecube's disc drive."
```

**Multiple Resources**
```javascript
gb.getAccessories(
	{ 
		limit: 5,
		fields: ['name', 'id']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(accessory =>{
				console.log(`${accessory.id} - ${accessory.name}`);
			});
		}
	}
);	
```
_Outputs:_
```
"1 - DualShock Controller"
"2 - Power Glove"
"3 - R.O.B."
"4 - Rock Band Drum Set"
"5 - Rock Band Wireless Guitar"
```