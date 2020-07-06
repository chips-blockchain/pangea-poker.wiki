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

### walletInfo

Player -> GUI
```
{ 
  method: "walletInfo", 
  addr: "RBHQ88xgPj9vuYKUMfdnCuwRePsqhZva4c", 
  balance: 0.7646675 
}
```
