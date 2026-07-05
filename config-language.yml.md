Generated with bank v5.0.8-RELEASE
```
# Edit messages from the plugin here.
# Use <nl> for new lines
Bank:
  Admin:
    Block:
      # Available: <block>
      Set: '&aBlock <block> set as bank'
      # Available: <block>
      Not: '&aBlock <block> is not a bank'
      # Available: <block>
      Remove: '&aBlock <block> removed as bank'
    Debug:
      Item:
        # Available: <url>
        Url: '&aUploaded item info to <url>, click to open/copy'
        Error: '&cUnable to upload item, please view console logs for errors'
        None: '&cPlease hold an item in your hand'
    Slots:
      # Available: <player>, <new_amount>
      Add: Added <amount> slots to <player>, new amount <new_amount>
      # Available: <player>
      Set: Set <player> slots to <amount>
    # Available: <version>
    Reload: Bank v<version> reloaded.
    # Available: <player>
    Loading: '&7Offline loading <player>, do ''/bank admin save'' when complete'
    Saved: '&aSaved opened player.'
    Inventory:
      Prefix: '&cAdmin'
    Permission:
      # Available: <player>
      Updated: '&aUpdated permissions for <player>.'
    Player:
      # Available: <player>
      Locked: '&a<player>''s account is locked.'
    Money:
      # Available: <player>, <money>
      Balance: '&a<player> has $<money> in the bank.'
      # Available: <player>, <amount>, <money>
      Add: '&aAdded $<amount> to <player>, new balance $<money>.'
      # Available: <player>, <amount>, <money>
      Subtract: '&aSubtracted $<amount> from <player>, new balance $<money>.'
    Exp:
      # Available: <player>, <exp>
      Balance: '&a<player> has <exp> in the bank.'
      # Available: <player>, <amount>, <exp>
      Add: '&aAdded <exp> exp to <player>, new balance <exp>.'
      # Available: <player>, <amount>, <exp>
      Subtract: '&aSubtracted <amount> exp from <player>, balance <exp>.'
Command:
  Title:
    # Available: <base>, <args>
    Format: '&7[&a<base>&b<args>&7]'
  Commands:
    # Available: <base>, <args>
    Format: '&f/&7<base>&b<args>'
  Message:
    # Available: <message>
    Format: '&7[&aBank&7] <message>'
  Unknown:
    # Available: <base>, <args>
    Format: '&cUnknown command /<base> <args>'
    # Available: <player>
    Player: '&cUnknown player <player>'
  'No':
    Permission: '&cYou do not have the permission to perform this command.'
  Not:
    Available: '&cThis command is not available.'
  Unable:
    # Available: <value>
    Parse: '&cUnable to parse <value>.'
Anvil:
  Item:
    Tab:
      Rename: Rename Tab <i>
  Exp:
    Wtihdraw: Withdraw
    Deposit: Deposit
    Send:
      Name: Enter Player Name
      Amount: Enter Amount
  Money:
    Wtihdraw: Withdraw
    Deposit: Deposit
    Send:
      Name: Enter Player Name
      Amount: Enter Amount
  Loan:
    Take:
      Out: Amount
    Payback:
      Set: Payback
      Amount: Payback
  Cheque:
    Recipient: Enter Recipient Name
    Amount: Enter Amount
  Message:
    Cheque:
      # Anvil prompt message for creating cheques
      Create: Create Cheque - Amount Player
Message:
  # Available: <message>
  Format: '&7[&aBank&7] <message>'
  Money:
    # Available: <money>, <tax>
    Deposit: '&aYou have deposited $<money> to the bank.'
    # Available: <money>, <tax>
    Withdraw: '&aYou have withdrawn $<money> from the bank.'
    # Available: <money>
    Balance: '&aYou have $<money> in the bank.'
    Not:
      # Available: <money>
      Enough: '&cYou do not have enough money to do that, your balance is $<money>.'
    # Available: <money>, <name>
    Sent: '&aSuccessfully sent $<money> to <name>'
    # Available: <money>, <name>
    Received: '&aReceived $<money> from <name>'
    Interest:
      # Available: <amount>
      Gained: '&aYou gained $<amount> in interest'
    Storage:
      # Available: <max>
      Full: '&aYour bank money storage is full <max>'
  Exp:
    # Available: <exp>, <tax>
    Deposit: '&aYou have deposited <exp> exp to the bank.'
    # Available: <exp>, <tax>
    Withdraw: '&aYou have withdrawn <exp> exp from the bank.'
    # Available: <exp>
    Balance: '&aYou have <exp> exp in the bank.'
    Not:
      # Available: <exp>
      Enough: '&cYou do not have enough exp to do that.'
    # Available: <exp>, <name>
    Sent: '&aSuccessfully sent <exp> to <name>'
    # Available: <exp>, <name>
    Received: '&aReceived <exp> from <name>'
    Interest:
      # Available: <amount>
      Gained: '&aYou gained <amount> in exp interest'
    Storage:
      # Available: <max>
      Full: '&aYour bank exp storage is full <max>'
  Permission:
    # Available: <permission>
    Requirement: '&cYou require permission: <permission> to do that.'
  Loans:
    Payback:
      # Available: <amount>
      Amount: '&aYou payed back $<amount> of your loans'
    Interest:
      # Available: <amount>
      Gained: '&aYour loans gained $<amount> in interest'
  Bank:
    Locked: '&cBank locked/loading please wait'
    Unlocked: '&aBank unlocked!'
  Pin:
    Enter:
      Before: '&cYou must enter your pin before doing that.'
  Item:
    Merge:
      # Available: <amount>, <formatted_amount>
      Count: '&ex<formatted_amount>'
  Info:
    Border: '&a-----------------------------------------------------'
    View:
    - '&b Welcome <player_name>'
    - '&b Bank balance $<bank_money>'
    - '&b Bank exp <bank_exp>, <bank_exp_level> levels'
    - '&b Money interest in <bank_interest_money_minutes> minutes (<bank_interest_money_seconds> seconds)'
    - '&b Exp interest in <bank_interest_exp_minutes> minutes (<bank_interest_exp_seconds> seconds)'
  Top:
    Money:
      Border: '&a-----------------------------------------------------'
      # Available: <number>, <name>, <amount>
      Info: '&7<number>. &a<name>: &6$<amount>'
    Exp:
      Border: '&a-----------------------------------------------------'
      # Available: <number>, <name>, <amount>
      Info: '&7<number>. &a<name>: &6$<amount>'
  World:
    Disabled: '&cBank disabled in this world.'
  Gamemode:
    # Available: <gamemode>
    Disabled: '&cBank disabled for <gamemode>.'
  Baltop:
    # Available: <size>
    Ordering: '&6Ordering balances of &c<size>&6 users, please wait...'
    # Available: <command>, <next>,
    Header:
    - '&6Top balances (<date>)'
    - '&e---- &6Balancetop &e-- &6Page &c<page>&6/&c<max_page> &e----'
    - '&6Server Total: &c$<total>'
    # Available: <index>, <name>, <amount>
    Format: '&f<index>. <name>: $<amount>'
    # Available: <command>, <next>, <date>, <size>, <total>, <page>, <max_page>
    Footer:
    - '&6Type &c/<command> <next>&6 to read the next page.'
  Cheque:
    # Invalid cheque item
    Invalid:
      # Invalid input for cheque creation
      Input: '&cInvalid input. Please enter valid amount.'
      # Invalid amount format entered
      Amount: '&cInvalid amount format.'
      # Invalid cheque data or corrupted
      Data: '&cInvalid cheque data.'
    Amount:
      Too:
        # Amount below minimum threshold
        Low:
          With:
            # Available: {amount}
            Min: '&cMinimum cheque amount is {amount}'
        # Amount above maximum threshold
        High:
          With:
            # Available: {amount}
            Max: '&cMaximum cheque amount is {amount}'
    Recipient:
      Not:
        # Recipient player not found
        Found: '&cPlayer not found.'
    Insufficient:
      # Not enough money to create cheque
      Funds: '&cInsufficient funds.'
    Creation:
      # Failed to create cheque
      Failed:
        # Cheque creation failed but money was refunded
        Refund: '&cFailed to create cheque - money refunded.'
    Book:
      Insufficient:
        # Not enough money to buy cheque book
        Funds: '&cInsufficient funds to purchase cheque book.'
      # Cheque book purchased successfully
      Purchased: '&aCheque book purchased!'
      # Player needs a cheque book to create cheques
      Required: '&cYou need a cheque book to create cheques.'
      'No':
        Uses: '&cYour cheque book has no uses remaining.'
      # Cheque book has been consumed after last use
      Consumed: '&eYour cheque book has been consumed after the last use.'
    # Cheque system is disabled
    Disabled: '&cCheques are disabled.'
    Created:
      # Available: {amount}, {recipient}
      Success: '&aCreated cheque for {amount} made out to {recipient}'
    Not:
      # Cheque no longer exists in database
      Exists: '&cThis cheque no longer exists or has been invalidated.'
      For:
        # Cheque is not made out to this player
        You: '&cThis cheque is not made out to you.'
    Already:
      # Cheque has already been redeemed
      Redeemed:
        Or:
          # Cheque already redeemed or invalid
          Invalid: '&cThis cheque has already been redeemed or is no longer valid.'
    Redeemed:
      # Available: {amount}
      Success: '&aSuccessfully redeemed cheque for ${amount}'
Transaction:
  Money:
    # Transaction: Money deposit. Available: <amount>
    Deposit: Deposited $<amount> to your bank.
    # Transaction: Money withdrawal. Available: <amount>
    Withdrawal: Withdrew $<amount> from your bank.
    Send:
      # Transaction: Money sent to. Available: <amount>, <name>
      To: Sent $<amount> to <name>.
    Receive:
      # Transaction: Money received from. Available: <amount>, <name>
      From: Received $<amount> from <param>.
    # Transaction: Money interest. Available: <amount>
    Interest: Gained $<amount> in interest.
    # Transaction: Money tax. Available: <amount>, <desc>
    Tax: Paid $<amount> in tax.
  Exp:
    # Transaction: EXP deposit. Available: <amount>
    Deposit: Deposited <amount> exp to your bank.
    # Transaction: EXP withdrawal. Available: <amount>
    Withdrawal: Withdrew <amount> exp from your bank.
    Send:
      # Transaction: EXP sent to. Available: <amount>, <name>
      To: Sent <amount> exp to <param>.
    Receive:
      # Transaction: EXP received from. Available: <amount>, <name>
      From: Received <amount> exp from <param>.
    # Transaction: EXP interest. Available: <amount>
    Interest: Gained <amount> exp in interest.
    # Transaction: EXP tax. Available: <amount>, <desc>
    Tax: Paid <amount> exp in tax.
Exp:
  History:
    Date:
      # Date format for EXP history entries
      Format: HH:mm MMM dd, yyyy
    Delta:
      # Delta format for days ago, e.g. '2d ago'. Available: <days>, <hours>, <minutes>
      Days: <days>d ago
      # Delta format for hours ago, e.g. '3h ago'. Available: <days>, <hours>, <minutes>
      Hours: <hours>h ago
      # Delta format for minutes ago, e.g. '15m ago'. Available: <days>, <hours>, <minutes>
      Minutes: <minutes>m ago
Money:
  History:
    Date:
      # Date format for MONEY history entries
      Format: HH:mm MMM dd, yyyy
    Delta:
      # Delta format for days ago, e.g. '2d ago'. Available: <days>, <hours>, <minutes>
      Days: <days>d ago
      # Delta format for hours ago, e.g. '3h ago'. Available: <days>, <hours>, <minutes>
      Hours: <hours>h ago
      # Delta format for minutes ago, e.g. '15m ago'. Available: <days>, <hours>, <minutes>
      Minutes: <minutes>m ago
Format:
  Thousand: K
  Million: Million
  Billion: Billion
  Trillion: Trillion
  Quadrillion: Quadrillion
  Quintillion: Quintillion
  Sextillion: Sextillion
  Septillion: Septillion
  Octillion: Octillion
  Nonillion: Nonillion
  Decillion: Decillion
  Undecillion: Undecillion
  Duodecillion: Duodecillion
  Tredecillion: Tredecillion
  Quattuordecillion: Quattuordecillion
  Quinquadecillion: Quinquadecillion
  Sedecillion: Sedecillion
  Septendecillion: Septendecillion
  Octodecillion: Octodecillion
  Novendecillion: Novendecillion
  Vigintillion: Vigintillion
  Unvigintillion: Unvigintillion
  Duovigintillion: Duovigintillion
  Tresvigintillion: Tresvegintillion
  Quattuorvigintillion: Quattuorvigintillion
  Quinquavigintillion: Quinquavigintillion
  Sesvigintillion: Sesvigintillion
  Septemvigintillion: Septemvigintillion
  Octovigintillion: Octovigintillion
  Novemvigintillion: Novemvigintillion
  Trigintillion: Trigintillion
  Untrigintillion: Untrigintillion
  Duotrigintillion: Duotrigintillion
  Trestrigintillion: Trestrigintillion
  Quattuortrigintillion: Quattuortrigintillion
  Quinquatrigintillion: Quinquatrigintillion
  Sestrigintillion: Sestrigintillion
  Octotrigintillion: Octotrigintillion
  Noventrigintillion: Noventrigintillion
  Quadragintillion: Quadragintillion

```