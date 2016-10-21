# Methods
- getReview(options, callback)
- getReviews(options, callback)

# Examples
**Single Resource**
```javascript
gb.getReview(
	{
		id: 748
	}, 
	function(error, response, json){
		if(!error  && response.statusCode == 200){
			console.log(`${json.results.game.name} review by ${json.results.reviewer}: ${json.results.score} / 5 stars`);
		}
	}
);
```
_Outputs:_
```
"No Man's Sky review by Alex: 3 / 5 stars"
```

**Multiple Resources**
```javascript
gb.getReviews(
	{
		limit: 5,
		fields: ['game', 'score']
	}, 
	function(error, response, json){
		if(!error  && response.statusCode == 200){
			console.log('First 5 reviews: ');
			json.results.forEach(result =>{
				console.log(`${result.game.name}: ${result.score} / 5 stars`);
			});
		}
	}
);
```
_Outputs:_
```
First 5 reviews: 
SingStar: 4 / 5 stars
Haze: 2 / 5 stars
Metal Gear Solid 4: Guns of the Patriots: 5 / 5 stars
Poker Smash: 4 / 5 stars
Battlefield: Bad Company: 5 / 5 stars
```