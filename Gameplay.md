This is going to be a detailed overview of how games go in Simple Paintball so you know what to expect and to see if anything goes wrong when playing a game.
1. When you join a game you go to the lobby. Here you can change the weapon you're going to use for the game. Scrolling over the wool blocks will show you the name of the weapon, you can see the name of the weapon. Right clicking the wool block will select the gun to use during the game.
2. Each time a player joins the lobby, it checks to see if the minimum number of players has been met. Once the minimum number of players is met, the countdown to the game starts. This number is configurable under `lobby-time`. 
   * If have the permission `paintball.admin` you can immediately start the game with `/pb start` (You have to be in the lobby as well)
3. Once the lobby countdown reaches 0. You get assigned teams and the weapon you choose in the lobby and teleport to your respective team's spawn location. The game timer starts at the configured number under `game-time`
4. You can shoot the guns right-clicking with them. If you want to leave the game at any time, use: '/pb leave`
5. Score points for your team by shooting the opposing team, you can see how many points your team has on the side of your screen.
6. Once the game timer ends, the team that has the most kills is announced and will be given the currency configured under `Economy.Reward-Team` if you have Vault API as a plugin. (You can set this number to 0 to turn this feature off).
7. Stats about the player's wins and kills get saved to a local .db file in the Simple_PaintBall folder, and you can use `/pb leaderboard <wins | kills>` to see the top 10 players with the most wins/kills. 
7. Finally the players are teleported back to the arena's end location with their original inventory and gamemode restored.

If your experience deviates from the gameplay described here, please create an issue or join the Discord server