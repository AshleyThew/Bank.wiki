# Locking Mechanism

The `Locking Mechanism` is an essential part of the banking system for networks with multiple servers. This function has a very important role in ensuring the safety and integrity of your player's data.

Imagine a player is playing the game on one server and switchs to another, before the first server is able to save the second trying to access the player's bank data. This could lead to problems like data corruption or duplication as seen in many buggy plugins.

To prevent this, the `Locking Mechanism` locks the players account while they are online in one server. It's like having a personal security guard who locks a players bank account as soon as they log in and keeps it locked until they log out. This ensures that no other server accesses or overwrites their data whilst logged in.

Now, when the player switches servers, the locking mechanism detects that the player's data is unlocked. It automatically recognizes that the player has logged out from the previous server and is now logging into a new server. At this point, the locking mechanism takes action and loads the player's data in the new server, ensuring a seamless transition.

This feature is a great asset to the plugin as it provides an extra layer of security to player's data, ensuring a smooth gaming experience by preventing any potential data issues. So, while your players are busy enjoying your game, the plugin is working in the background, protecting your player's bank.

