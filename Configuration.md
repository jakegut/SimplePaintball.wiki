```
# Track the number of wins and kills a player has, by setting Track to true
Stats: 
  Track: false

# This is the amount of time in seconds a player is invincible when the respawn
Gameplay:
  Spawn-Time: 3 

# This how long the the lobby will stay open for players to join once the amount of minimum players is reached
lobby-time: 60 

# You can set the vocabulary of the words "kills" and "killed" by changing these variables
In-Game: 
  Kills: Kills
  Killed: Killed

# If you have the Vault Plugin along with a supported economy plugin, you can reward the players of the winning team 
# this amount of money
Economy: 
  Reward-Team: 1000

# This is how long a game lasts in seconds
game-time: 240

# This is where the information for the arenas is stored
arenas:
   ....
```

### Note:
If you edit the values in `arenas` while the server is running and want to save the changes. Use `/pb reload` to use the updated config.yml