```ts
function setSecrets(joinSecret: string, spectateSecret: string, matchSecret: string): void
```
Set the hashed secrets for the "Ask to join" and "Spectate" functionality

`joinSecret`: unique hashed string for chat invitations and Ask to Join

`spectateSecret`: unique hashed string for Spectate button

`matchSecret`: (for future use) unique hashed string for a player's match