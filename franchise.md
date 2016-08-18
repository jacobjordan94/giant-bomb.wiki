# Methods
- getFranchise(options, callback)
- getFranchises(options, callback)

# Examples
**Single Resource**
```javascript
gb.getFranchise(
	{ 
		id: 456,
		fields: ['name', 'games']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(`Releases in the ${json.results.name} franchise:`);
			json.results.games.forEach(game => {
				console.log('\t' + game.name);
			});
		}
	}
);
```
_Outputs:_
```
Releases in the Persona franchise:
        Persona 2: Innocent Sin
        Persona 2: Eternal Punishment
        Shin Megami Tensei: Persona 4
        Shin Megami Tensei: Persona 3 Portable
        Shin Megami Tensei: Persona
        Persona 5
        Shin Megami Tensei: Persona 2 - Innocent Sin
        Persona 4 Golden
        Shin Megami Tensei: Persona 3 FES
        Persona 4: Arena Ultimax
        Persona Q: Shadow of the Labyrinth
        Persona 4: Dancing All Night
        Persona 4 Arena
        Shin Megami Tensei: Persona 3
        Revelations: Persona
        Persona 4 the PACHINKO
        Persona 4 The Card Battle
```

**Multiple Resources**
```javascript
gb.getFranchises(
	{ 
		limit: 5,
		fields: ['id']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(franchise =>{
				gb.getFranchise(
					{
						id: franchise.id,
						fields: ['name', 'games']
					},
					function(err, resp, obj){
						console.log(`${obj.results.games.length} games ` + 
									`in the ${obj.results.name} franchise.`
						);
					}
				);
			});
		}
	}
);	
```
_Outputs:_
```
31 games in the Metal Gear franchise.
16 games in the Warcraft franchise.
14 games in the Halo franchise.
14 games in the Metroid franchise.
198 games in the Mario franchise.
```