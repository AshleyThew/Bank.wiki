This plugin requires my [Core](https://www.spigotmc.org/resources/core.56780/) plugin

Normal Setup:
1. Download the plugin and drop it into your plugins folder.
2. Restart your server and your good to go

MYSQL Setup:
1. Download the plugin and drop it into your plugins folder.
2. Restart your server
3. Edit the config.yml SaveType to "MYSQL"
4. Edit the mysql.yml to your MySQL information. Restart your server again

(Note: Depending on how big the bank sizes are and how many items are in them, with mysql it may take a while to save the bank, please consider this when setting the default slots and max slots in the config.yml)

NPCS:
1. Install citizens
2. Create an npc eg /np create PLAYER Banker
3. Do /trait add bank-trait

Chests/Blocks/Signs:
1. Look at the block you wish to use
2. Run the command '/bank admin add block' 
3. Click the block to ensure it works

