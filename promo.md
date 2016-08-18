# Methods
- getPromo(options, callback)
- getPromos(options, callback)

# Examples
**Single Resource**
```javascript
gb.getPromo(
	{
		id: 1,
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name);
			console.log('\t' + json.results.deck);
		}
	}
);
```
_Outputs:_
```
Bad Company Review
        Bad Company has satisfying explosions that make it a winner.
```

**Multiple Resources**
```javascript
gb.getPromos(
	{
		limit: 5,
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(promo => {
				console.log(promo.name);
				console.log('\t' + promo.deck);
				console.log();
			});
		}
	}
);
```
_Outputs:_
```
Quick Look: Hitman: Episode 4: Bangkok
        Brad and Jeff spend one night in Bangkok and get their kicks above the waistline, sunshine.

Unfinished: Titanfall 2 Technical Test 08/17/2016
        Jeff and Rorie drop from orbit directly onto some multiplayer servers to see what's up with these robots.

Quick Look: Grow Up
        Brad and Jeff might not ever want to grow up, but we'll get them started with dressing up, collecting flowers, and jet packs.

Quick Look: Seum: Speedrunners from Hell
        Look. If the devil took my beer, I'd be pretty seum as well.

Alt+F1: 94 - MotoGP Austria 2016
        Now that we're all MotoGP experts, we don't have to grill Gurk about the best MotoGP races of the past decade, which fingers to use to brake, and whether motorcycles are all-wheel drive... but we do anyway.
```