# Methods
- getGenre(options, callback)
- getGenres(options, callback)

# Examples
**Single Resource**
```javascript
gb.getGenre(
	{
		id: 1,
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
Action
The "action" genre serves as a catch-all for many games from the 1970s and 1980s, before gaming diversified into distinct sub-genres.
```

**Multiple Resources**
```javascript
gb.getGenres({}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log('Listing all genres:');
			json.results.forEach(genre =>{
				console.log('\t' + genre.name);
			});
		}
	}
);	
```
_Outputs:_
```
Listing all genres:
        Action
        Strategy
        Sports
        Adventure
        Role-Playing
        Driving/Racing
        Simulation
        Educational
        Fighting
        Wrestling
        Shooter
        Real-Time Strategy
        Card Game
        Trivia/Board Game
        Compilation
        MMORPG
        Minigame Collection
        Puzzle
        Music/Rhythm
        Boxing
        Football
        Basketball
        Skateboarding
        Flight Simulator
        Tennis
        Billiards
        Fishing
        Golf
        Bowling
        Pinball
        Dual-Joystick Shooter
        First-Person Shooter
        Snowboarding/Skiing
        Baseball
        Light-Gun Shooter
        Text Adventure
        Brawler
        Vehicular Combat
        Hockey
        Soccer
        Platformer
        Track & Field
        Action-Adventure
        Fitness
        Block-Breaking
        Cricket
        Surfing
        Shoot 'Em Up
        Gambling
        MOBA
```