# Messages GUI -> player node

## Wallet

### Withdraw

Used to withdraw CHIPS from the players wallet to an address specified by the player.

```
{
      method: "withdraw",
      addr: string,
      amount: number
}

```

### WalletInfo

WalletInfo is sent in the beginning of the game, when the user joins the table. 

```
{ method: "walletInfo" }
```

Response

```

```

## Game

### Game

```
{ method: "game" }
```

### Player join

The method is sent when the user chooses a seat. GUI_playerID is the seat the user has chosen to seat at. (potentially we could change the naming so it is more consistent).

`There is also an inconsistency between Ids on the frontend and on the backend. Ids on the backend start with 0, ids on the frontend start with 1.`

```
{ method: "player_join", gui_playerID: id }
```

### Seats

https://github.com/chips-blockchain/bet/blob/master/docs/method_seats.md

### Reset 

```
{ method: "reset" }
```

## System messages

{ method: "backend_status" }


// Check or fold if time is up
sendMessage(nextAction, state, dispatch);