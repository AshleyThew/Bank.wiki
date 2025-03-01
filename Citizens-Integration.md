# Citizens Integration

The `Citizens Integration` interacts with the popular plugin [Citizens](https://ci.citizensnpcs.co/job/Citizens2/). Citizens is a plugin that allows the creation of NPCs (Non-Player Characters) within the game, which can perform a variety of interactions for the player.

In the context of the bank plugin, the `Citizens Integration` adds trait to these NPCs, essentially turning them into virtual bank tellers. This means that when a player interacts with an NPC that has this trait, they can access their bank account in the game.

Imagine walking into a bank in real life and interacting with a bank teller to access your account. This class allows for a similar experience in the virtual world of Minecraft. It's like having a personal bank teller in the game, ready to help you with your banking needs at any time.

This is a fantastic feature of the plugin as it adds a layer of immersion and convenience to the game. Players can easily access their bank accounts just by interacting with an NPC, making the banking system more accessible and user-friendly. It's a great way to integrate the banking system into the game world, enhancing the overall gaming experience.

## Setup

1. To set up the `Citizens Integration`, you need to have the [Citizens](https://ci.citizensnpcs.co/job/Citizens2/) plugin installed and loaded on your server.
2. Enable the type citizens in the bank `config.yml`
3. Once you have created an NPC, select the NPC and run the command `/trait add bank-trait`:

```yml
config.yml
Type:
    Citizens:
      # Enable Citizens / Use /trait add bank-trait
      Enabled: false
```

