# Methods
- getPerson(options, callback)
- getPeople(options, callback)

# Examples
**Single Resource**
```javascript
gb.getPerson(
	{
		id: 63395,
		fields: ['name', 'deck', 'first_credited_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name + ':');
			console.log('\n\t' + json.results.deck);
			console.log(`\n${json.results.name} was first credited in ${json.results.first_credited_game.name}`);
		}
	}
);
```
_Outputs:_
```
Hideo Kojima:

        Hideo Kojima is a game developer, producer, and director who has spent the bulk of his career making games in the Metal Gear series. He formerly ran his own studio at Konami called Kojima Productions.

Hideo Kojima was first credited in Penguin Adventure
```

**Multiple Resources**
```javascript
gb.getPeople(
	{
		limit: 10,
		offset: 200,
		fields: ['name', 'deck', 'first_credited_game']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(person =>{
				console.log(`${person.name} was first credited in ${person.first_credited_game.name}`);
			});
		}
	}
);
```
_Outputs:_
```
Ally Kates was first credited in RoadKill
Eric Malek was first credited in Kohan: Immortal Sovereigns
Dirk Jones was first credited in Realms of Chaos
Jesse Rolan was first credited in Call of Duty 3
Christian Easterly was first credited in Call of Duty 3
Kenn Hoekstra was first credited in Hexen II
Cameron Lamprect was first credited in Call of Duty 3
David Mertz was first credited in Half-Life: Opposing Force
Joey Alfeche was first credited in Axis & Allies
Dan Kramer was first credited in Star Trek: Voyager - Elite Force
```