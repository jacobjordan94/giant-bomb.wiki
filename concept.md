# Methods
- getConcept(options, callback)
- getConcepts(options, callback)

# Examples
**Single Resource**
```javascript
gb.getConcept(
	{ 
		id: 1,
		fields: ['name', 'first_appeared_in_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(`The ${json.results.name} first appeared in ${json.results.first_appeared_in_game.name}.`);
		}
	}
);
```
_Outputs:_
```
The Double Jump first appeared in Dragon Buster.
```

**Multiple Resources**
```javascript
gb.getConcepts(
	{ 
		limit: 10,
		fields: ['name', 'first_appeared_in_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(concept => {
				console.log(`${concept.name} first appeared in ${concept.first_appeared_in_game.name}.`);
			});
		}
	}
);	
```
_Outputs:_
```
Double Jump first appeared in Dragon Buster.
Easter Egg first appeared in Missile Command.
Projectiles first appeared in Galactic Warriors.
Uber Trick System first appeared in Airboarder 64.
Wall Jump first appeared in Rastan.
Quick Time Event first appeared in Wild Gunman.
Speed Blur first appeared in Speed Race.
Teleportation first appeared in Asteroids.
Gamebreaker first appeared in NBA Street.
Fatality first appeared in Reikai Doushi.
```