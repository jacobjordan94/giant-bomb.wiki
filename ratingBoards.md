# Methods
- getRatingBoard(options, callback)
- getRatingBoards(options, callback)

# Examples
**Single Resource**
```javascript
gb.getRatingBoard(
	{
		id: 1,
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			console.log(`${json.results.name}: ${json.results.deck}`);
		}
	}
);
```
_Outputs:_
```
ESRB: North American Rating Board
```

**Multiple Resources**
```javascript
gb.getRatingBoards(
	{
		fields: ['name', 'deck']
	}, 
	function(error, reponse, json){
		if(!error  && reponse.statusCode == 200){
			json.results.forEach(board =>{
				console.log(`${board.name}: ${board.deck}`);
			});
		}
	}
);
```
_Outputs:_
```
ESRB: North American Rating Board
PEGI: European Rating Board
CERO: Japanese Rating Board
USK: German Rating Board
OFLC: Australian and New Zealand Rating Board
BBFC: UK Rating Board
```