# Methods
- getCompany(options, callback)
- getCompanies(options, callback)

# Examples
**Single Resource**
```javascript
gb.getCompany(
	{ 
		id: 6669,
		fields: ['name', 'developed_games']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(json.results.name);
			json.results.developed_games.forEach(game => {
				console.log(game.name);
			});
		}
	}
);		
```
_Outputs:_
```
Ronimo Games
Swords & Soldiers II
Awesomenauts
Swords & Soldiers
```

**Multiple Resources**
```javascript
gb.getCompanies(
	{ 
		limit: 5,
		fields: ['name', 'website']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(company =>{
				console.log(`${company.name} - ${company.website ? company.website : 'No website provided'}`);
			});
		}
	}
);
```
_Outputs:_
```
Electronic Arts - http://www.ea.com
The Hit Squad - No website provided
Gremlin Interactive Ltd. - http://www.gremlin.co.uk/
Delete - No website provided
Domark Software - No website provided
```