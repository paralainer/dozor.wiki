**POST** */api/game* - create game

>Input:
>
```json
{"name": "<game_name>"}
```    
>
>Output:
>
```json
{"gameId": "<created_game_id>"}
```

**PUT** */api/game/team* - add team to game 

>Input:
>
```json
{"team":
  {
   "name": "<team_name>"
  },
  "gameId": "<game_id>"
}
```    
>
>Output:
```json
{"teamCode": "<team_code_to_connect_to_game>"}
```    


**DELETE** */api/game/team* - add team to game 

>Input:
>
```json
{"teamName":
  {
   "name": "<team_name>"
  },
  "gameId": "<game_id>"
}
```    
>
>Output is empty
