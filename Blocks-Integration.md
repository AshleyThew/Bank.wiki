# Blocks Integration
The `Blocks Integration` allows admins to designate certain blocks in the game world as "banking blocks".

Imagine walking around in the game and coming across a special block. When you click on this block, it opens up your bank, it's like having ATM machines scattered around in the game world, providing easy access to your stored items, money and exp.

This feature is a great addition to the plugin as it integrates the banking system into the game world, making it more immersive and convenient for the players. It allows players to access their bank accounts from various locations in the game, without needing to go to a specific place or use a specific command.

In addition, this feature gives game administrators the flexibility to decide where these banking blocks should be placed. They can strategically place these blocks in areas where players frequently visit, making banking more accessible for everyone.

## Setup

To setup a block as a banking block:
1. Enable the type block in the `config.yml`
2. Look at the block and run the command: `/bank admin add block`
3. Ensure players have the correct permission to use the block

```yml
config.yml
Block:
    # Enable blocks /bank admin add block
    Enabled: true
    # Enabled block locations
    Locations: []
```

```yml
conf/permissions.yml:
Open:
    Block:
      Permission: bank.open.block
      Check: true
```