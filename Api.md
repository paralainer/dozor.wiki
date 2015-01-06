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

**GET** */api/game/teams* - get list of game teams 

>Input:
```json
{"gameId": "<game_id>"}
```    
>
>Output:
```json
{"teams": [
 {
  "name": "<team_name>",
  "code": "<team_code>",
  "progress": "<tasks_completed_during_current_game>",
  "time": "<current_game_time>",
  "currentTask": {
     "name": "<task_name>",
     "time": "<task_execution_time>",
     "limit": "<task_time_limit>",
     "progress": "<progress_description>" 
   }
 },
 ...
]}
```    

