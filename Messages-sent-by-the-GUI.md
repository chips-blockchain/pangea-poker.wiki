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

WalletInfo is sent in the beginning of the game, when the user join the table. 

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