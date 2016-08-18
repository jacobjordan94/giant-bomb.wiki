# Methods
- getCharacter(options, callback)
- getCharacters(options, callback)

# Examples
**Single Resource**
```javascript
gb.getCharacter(
	{ 
		id: 75,
		fields: ['name', 'real_name', 'games']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name);
			console.log(json.results.real_name);
			json.results.games.forEach(game => {
				console.log(game.name);
			});
		}
	}
);	
```
_Outputs:_
```
Solid Snake
David
Metal Gear Solid V: Ground Zeroes
Metal Gear Solid: The Legacy Collection 1987-2012
Metal Gear Solid HD Collection
Metal Gear Arcade
Monster Hunter Portable 3rd
Merry Gear Solid 2: Ghosts of Christmas Past
Scribblenauts
Metal Gear Solid Touch
New International Track & Field
Metal Gear Online
Metal Gear Solid 4 Database
Metal Gear Solid 4: Guns of the Patriots
Metal Gear Solid Mobile
Super Smash Bros. Brawl
Metal Gear Solid: Portable Ops Plus
Merry Gear Sol!d: Secret Santa
Metal Gear Solid: Portable Ops
Mainichi Issho
Metal Gear Solid: Digital Graphic Novel
Ape Escape 3
Metal Gear Solid 3: Subsistence
Metal Gear Ac!d 2
Shin Bokura no Taiyou Gyakushuu no Sabata
Yu-Gi-Oh! 7 Trials to Glory: World Championship Tournament 2005
Metal Gear Ac!d
Metal Gear Solid 3: Snake Eater
Boktai 2: Solar Boy Django
Metal Gear Solid: The Twin Snakes
Dream Mix TV World Fighters
Metal Gear Solid 2: Substance
Evolution Skateboarding
The Document of Metal Gear Solid 2
Metal Gear Solid 2: Sons of Liberty
Metal Gear Solid
Metal Gear Solid: VR Missions
Metal Gear Solid
Metal Gear 2: Solid Snake
Snake's Revenge
Metal Gear
```

**Multiple Resources**
```javascript
gb.getCharacters(
	{ 
		limit: 5,
		fields: ['name', 'real_name']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(character => {
				console.log(`${character.name} - ${character.real_name}`);
			});
		}
	}
);		
```
_Outputs:_
```
Scorpion - Hanzo Hasashi
Sub-Zero - Kuai Liang
Razor Callahan - Clarence Callahan
Mr. Domino - null
Zelda - null
```