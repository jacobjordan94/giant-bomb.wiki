# Methods
- getObject(options, callback)
- getObjects(options, callback)

# Examples
**Single Resource**
```javascript
gb.getObject(
	{
		id: 1,
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name+':');
			console.log('\t' + json.results.deck);
		}
	}
);
```
_Outputs:_
```
Sword:
        A length of exceptionally sharp metal with a handle, used for centuries as the go-to killing device for the human race. It's dead simple: you stick the pointy end in the thing you want to die. Or you could always slash them with the equally sharp sides. That works too.
```

**Multiple Resources**
```javascript
gb.getObjects(
	{
		limit: 5,
		fields: ['name', 'first_appeared_in_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(obj =>{
				console.log(`The ${obj.name} first appeared in ${obj.first_appeared_in_game.name}.`);
			});
		}
	}
);
```
_Outputs:_
```
The Sword first appeared in Heiankyo Alien.
The Snowboard first appeared in Ski or Die.
The Yashichi first appeared in Vulgus.
The Cardboard Box first appeared in Metal Gear.
The Grapple first appeared in Roc 'N Rope.
```