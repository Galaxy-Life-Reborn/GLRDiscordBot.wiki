This is the category that contains all commands regarding the flash game.  
Useful commands to diplay data like game statistics, alliances, friends, etc... .

## !profile [user]
Will show basic information about a user, such as his name, id, avatar and friend count.  
*If no user is provided, the username of the person who executed the command will be looked up.*  

## !statistics [user]
Will show in-game statistics about a user, such as his starbase level, colony count and much more!  
*If no user is provided, the username of the person who executed the command will be looked up.*  

## !status
Shows the current status of the flash servers.  

## !leaderboard [type]
Shows the leaderboard with the given type.  
Currently all available types are `levels` and `chips`. If none is provided, `levels` is shown.

## !alliance <name>
Will look up an in-game alliance by its name, and display information about it.  

## !members <name>
Will show a list of all the members in that alliance. (names and ids)  

## !compare <user1> [user2]
Will compare two users their in-game level and experience, and show how much exp is needed to catch up.  
*If no user is provided, the username of the person who executed the command will be taken as comparison.*  

## !friends [user]
Will show a list of all that user's friends. (names and ids)  
*If no user is provided, the username of the person who executed the command will be looked up.*  

## !buildawall <user1> <user2> [fact]
Displays an advanced version of the !compare command.  
Current list of possible facts is: `firebit`, `sb`, `walls`, `warp gates`. If none is provided a random one is picked.