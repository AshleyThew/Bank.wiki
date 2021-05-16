The default permissions.yml generated on 1.16.3
```
# Edit additional permissions
# Permission node parameters
# Required: Permission, Check
Permission:
  Send:
    Message: true
  Open:
    Sign:
      Permission: bank.open.sign
      Check: true
    Citizens:
      Permission: bank.open.citizens
      Check: true
    Block:
      Permission: bank.open.block
      Check: true
  Sign:
    Place:
      Permission: bank.sign.place
      Check: true
  Loan:
    # Give a player the permission: bank.loan.interest.0.5 for 0.5% interest
    # Lowest value will be taken from the user bank.loan.interest.0.5 & bank.loan.interest.0.1 will select 0.1% interest
    Interest:
      Permission: bank.loan.interest.
      Check: true
    # Give a player the permission: bank.loan.amount.1000.5 for a $1000.50 maximum loans
    # Use main config to enable combined totals, bank.loan.amount.1000.5 & bank.loan.amount.10.5 would be a total of $1011.00
    Amount:
      Permission: bank.loan.amount.
      Check: true
  Admin:
    # Note this permission can't be disabled for security reasons.
    Inventory: bank.admin.inventory.open
```