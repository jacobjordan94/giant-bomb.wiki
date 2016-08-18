# Methods
- getGameRating(options, callback)
- getGameRatings(options, callback)

# Examples
**Single Resource**
```javascript
gb.getGameRating(
	{ 
		id: 1
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.dir(json.results.name);
		}
	}
);
```
_Outputs:_
```
'ESRB: T'
```

**Multiple Resources**
```javascript
gb.getGameRatings({}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(rating => {
				console.log(rating.name);
			});
		}
	}
);
```
_Outputs:_
```
ESRB: T
PEGI: 16+
BBFC: 15
ESRB: E
PEGI: 3+
ESRB: K-A
OFLC: MA15+
OFLC: M15+
OFLC: G
OFLC: G8+
ESRB: M
BBFC: 18
PEGI: 7+
CERO: All Ages
BBFC: PG
BBFC: 12
ESRB: AO
CERO: 18+
CERO: A
ESRB: EC
CERO: C
CERO: 15+
ESRB: E10+
BBFC: U
OFLC: M
CERO: D
CERO: B
CERO: Z
PEGI: 12+
PEGI: 18+
OFLC: PG
OFLC: R18+
```