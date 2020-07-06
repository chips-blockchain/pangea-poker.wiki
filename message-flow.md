# Messages between GUI and backend

## Messages Player


### deal

Player -> GUI
```
{
  deal: {
​​    balance: 10
​    dealer: 1
  },
  holecards: [null, null]
  method: "deal"
}
```

### connect

Socket connection message

GUI -> Player 

`Connect`


### join_info

Response to: `player_join`
Confirms the user seat or rejects it.

```
{
  method: "join_info",
  playerid: 3,
  seat_taken: 0/1
}
```


### player_join

Player chooses a seat and sends a request to confirm it

```
{
  method: "player_join",
  gui_playerID: 3,
  seat_taken: 0
}
```

### walletInfo

Player -> GUI
```
{ 
  method: "walletInfo", 
  addr: "RBHQ88xgPj9vuYKUMfdnCuwRePsqhZva4c", 
  balance: 0.7646675 
}
```
