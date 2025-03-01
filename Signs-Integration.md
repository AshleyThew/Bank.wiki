# Signs Integration
The `Signs Integration`, similar to the blocks integration allows admins to designate certain signs in the game world as "banking signs".

While sign systems have been somewhat replaced with newer options in mosts plugins, the `Signs Integration` brings back the simplicity and convenience of this feature, enhancing the overall gaming experience. It's a nod to the classic gaming experience, while still providing the functionality and convenience that modern players expect.

## Setup

To setup a sign as a banking sign:
1. Enable the type sign in the `config.yml`
2. Place down a sign and write on the first line: `[bank]`
3. Ensure players have the correct permission to use the block

```yml
config.yml
Sign:
    # Enable Signs
    Enabled: true
    # Sign Text
    Text: '&2[Bank]'
```

```yml
conf/permissions.yml:
Open:
    Sign:
      Permission: bank.open.sign
      Check: true
```