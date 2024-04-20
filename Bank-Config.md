Here you can see the full bank config updated with all explanations.
<details>
  <summary>Spoiler warning</summary>
  
  Spoiler text. Note that it's important to have a space after the summary tag. You should be able to write any markdown you want inside the `<details>` tag... just make sure you close `<details>` afterward.
  
  ```javascript
  console.log("I'm a code block!");
</details>
```yaml
# If you want to know more about bank guis: https://github.com/Pulsih/BankPlus/wiki/Bank-Config
Title: "&a&lBANK" # You can use color codes or HEX, it must be not null.
Lines: 5 # You can choose a max of 6 and a minimum of 1
Update-Delay: 10 #In ticks, put 0 to disable | The delay in ticks where the lore will update
Filler: # This is a way to fill the empty spaces in the gui with a common item.
  Enabled: true
  Material: "WHITE_STAINED_GLASS_PANE"
  Glowing: false

# If the settings are not specified and the multiple
# bank module is enabled, the plugin will use the
# default item format to show the bank.
Settings:
  # The permission needed to open the bank, remove
  # or put "" to make it accessible to everyone.
  Permission: "bankplus.use" 
  # The permission to access the bank with the command /bank, if not accessible, the interest won't work unless you enable the option below and the banktop won't calculate the money in this bank.

  # Enable this setting to allow players to receive
  # interest even if they cannot access the
  # bank (useful with servers that access the bank
  # only from the force command cmd)
  Give-Interest-If-Not-Available: false

  # This is the item that will be showed up in the
  # banks-gui if the multiple-banks module is enabled.
  #
  # You can also use heads and placeholders.
  BanksGuiItem: # The section below is used when enabling the multiple banks gui. It is pretty much self explanatory.
    # The item showed in the banks gui
    # if this bank is available.
    Available:
      Material: "CHEST"
      Displayname: "&a&lBANK"
      Lore:
        - "&aYour main bank :)"
        - ""
        - "&7Bank capacity: &a%bankplus_capacity{bank}%"
        - "&7Bank level: &a%bankplus_level{bank}%"
        - "&7Bank money: &a%bankplus_balance_formatted{bank}%"
        - ""
        - "&aAvailable: &2YES"
      Glowing: true

    # The item showed in the banks gui
    # if this bank is unavailable.
    Unavailable:
      Material: "CHEST"
      Displayname: "&a&lBANK"
      Lore:
        - "&aYour main bank :)"
        - ""
        - "&7Bank capacity: &a%bankplus_capacity{bank}%"
        - "&7Bank level: &a%bankplus_level{bank}%"
        - "&7Bank money: &a%bankplus_balance_formatted{bank}%"
        - ""
        - "&aAvailable: &cNO"
        - "&aNeeded permission: &bbankplus.use"
      Glowing: true

# These are the bank upgrades, you can upgrade a bank
# by running the command /bank upgrade <bank> or by
# using the action in the gui "Upgrade".
#
# If the Upgrades section isn't specified, the bank will
# have no upgrades and will use the default values set
# in the config.yml
Upgrades:
  # This must be a number an indicates the bank level.
  1: # 1 Is the default level, it can't be lower than 1.
    Capacity: "50000"
    Interest: "5%"
    Offline-Interest: "2%"
  2:
    # The cost that a player will need to
    # pay to upgrade the bank to level 2.
    Cost: "5000"

    # You can put "" or remove this to not require any item.
    # Specify what items a player needs to have to upgrade to the level 2.
    # Format: ITEM_NAME-AMOUNT
    # You can also use "," to specify more items, check the 3* upgrade for an example.
    Required-Items: "DIAMOND-2"

    # Put false or remove this to not remove any item.
    # Choose if removing or not the required items in the player inventory.
    Remove-Required-Items: true

    # If the capacity is not specified, the bank will
    # have the default capacity set in the config.yml
    Capacity: "100000"

    # If the interest is not specified, the bank will
    # use the default interest rate from the config.yml
    Interest: "10%"

    # This offline interest will only work if the 'Different-Offline-Rate'
    # section is enabled in the config.yml, otherwise it will use the normal interest.
    Offline-Interest: "5%"
  3:
    Cost: "10000"
    Required-Items: "DIAMOND-4,EMERALD-2"
    Remove-Required-Items: true
    Capacity: "200000"
    Interest: "20%"
    Offline-Interest: "10%"

Items:
  # You can add as many items as you want.
  WithdrawButton1:
    Material: "EMERALD"
    Amount: 1
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &f500$"
    Slot: 11
    # You can edit the custom
    # model data of an item.
    #
    # Working only on 1.14.4+
    #CustomModelData: 10
    Lore:
      - ""
      - "&7Withdraw &a500$ &7from your bank."
      - "&8Taxes with 500$: &f%bankplus_calculate_withdraw_taxes_number_500%"
      - ""
    Glowing: true
    Actions:
      # Action list:
      # * The amount can be a number, a % or "CUSTOM"
      # - [WITHDRAW] <amount>
      # - [DEPOSIT] <amount>
      # - [UPGRADE] ( As the name says, is a shortcut for the command /bank upgrade )
      # - [PLAYER] <chat> ( Force the player to chat, it can also be a command. )
      # - [CONSOLE] <command> ( Without "/"! | Execute a console command. )
      # - [MESSAGE] <message> ( Send a message to the player. )
      - "[WITHDRAW] 500"

  WithdrawButton2:
    Material: "EMERALD"
    Amount: 1
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &f25%"
    Slot: 12
    Lore:
      - ""
      - "&7Withdraw &a25% &7of the money from your bank."
      - "&8Taxes with 25%: &f%bankplus_calculate_withdraw_taxes_percentage_25%"
      - ""
    Glowing: true
    Actions:
      - "[WITHDRAW] 25%"

  WithdrawButton3:
    Material: "EMERALD"
    Amount: 1
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &f50%"
    Slot: 21
    Lore:
      - ""
      - "&7Withdraw &a50% &7of the money from your bank."
      - "&8Taxes with 50%: &f%bankplus_calculate_withdraw_taxes_percentage_50%"
      - ""
    Glowing: true
    Actions:
      - "[WITHDRAW] 50%"

  WithdrawButton4:
    Material: "EMERALD"
    Amount: 1
    Slot: 20
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &fALL"
    Lore:
      - ""
      - "&7Withdraw &aall &7your money from your bank."
      - "&8Taxes with all money: &f%bankplus_calculate_withdraw_taxes_percentage_100%"
      - ""
    Glowing: true
    Actions:
      - "[WITHDRAW] 100%"

  WithdrawButton5:
    Material: "EMERALD"
    Amount: 1
    Slot: 30
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &fCUSTOM"
    Lore:
      - ""
      - "&7Withdraw a &acustom &7amount from your bank &a&nthrough chat&7."
      - ""
    Glowing: true
    Actions:
      - "[WITHDRAW] CUSTOM"

  Personal-Info:
    Material: "HEAD-%PLAYER%"
    Displayname: "&8&l* &a&lPERSONAL"
    Slot: 14
    Lore:
      - ""
      - "&7Account Name: &a%player_name%"
      - "&7Balance: &a%bankplus_balance_formatted%"
      - "&7Capacity: &a%bankplus_capacity_formatted%"
      - ""
      - "&7Wait &a%bankplus_interest_cooldown% &7to get interest!"
      - "&7Expected money from the next interest: &a%bankplus_next_interest_formatted%"
      - "&7Interest rate: &a%bankplus_interest_rate%%"
      - "&7Offline interest rate: &a%bankplus_offline_interest_rate%%"
      - ""
      - "&7&o(( %bankplus_withdraw_taxes% Withdraw Taxes. %bankplus_deposit_taxes% Deposit Taxes. ))"
    Glowing: true

  How-Does-It-Work:
    Material: "HEAD-<eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMzU3NDcwMTBkODRhYTU2NDgzYjc1ZjYyNDNkOTRmMzRjNTM0NjAzNTg0YjJjYzY4YTQ1YmYzNjU4NDAxMDVmZCJ9fX0=>"
    Displayname: "&8&l* &a&lHOW DOES IT WORK?"
    Slot: 23
    Lore:
      - ""
      - "&7This is a bank, you can &adeposit &7all your"
      - "&7money here to keep them &asafe&7, your money"
      - "&7kept in the bank will &aincrease &7thanks to"
      - "&7the &a&ninterest&7, which gives you a percentage of"
      - "&7your money in the &abank&7!"
      - ""
    Glowing: true

  Upgrade:
    Material: "DIAMOND"
    Amount: 1
    Slot: 32
    Displayname: "&8&l[&a&lUPGRADE &9&lBANK&8&l]"
    Lore: 
    # This is a way to show different lores at different levels. Use "Default" as default lore, and put the number of the level to show that lore at that selected level.
      Default:
        - ""
        - "&7Upgrade your bank to the next level!"
        - ""
        - "&7Level: &7%bankplus_level% &8-> &a%bankplus_next_level%"
        - "&7Upgrade Cost: &a%bankplus_next_level_cost%"
        - "&7Required Items: &b%bankplus_next_level_required_items%"
        - ""
        - "&bNew statistics:"
        - " &8* &aCapacity: &f%bankplus_next_level_capacity%"
        - " &8* &aInterest: &f%bankplus_next_level_interest_rate%"
        - " &8* &aOffline interest: &f%bankplus_next_level_offline_interest_rate%"
        - ""
      3:
        - ""
        - "&2Your bank is maxed out!"
        - ""
        - "&bStatistics:"
        - " &8* &aLevel: &b%bankplus_level%"
        - " &8* &aCapacity: &f%bankplus_capacity%"
        - " &8* &aInterest: &f%bankplus_interest_rate%"
        - " &8* &aOffline interest: &f%bankplus_offline_interest_rate%"
        - ""
    Glowing: true
    Actions:
      - "[UPGRADE]"

  DepositButton1:
    Material: "EMERALD"
    Amount: 1
    Slot: 17
    Displayname: "&8&l[&9&lDEPOSIT&8&l] &f500$"
    Lore:
      - ""
      - "&7Deposit &a500$ &7in your bank."
      - "&8Taxes with 500$: &f%bankplus_calculate_deposit_taxes_number_500%"
      - ""
    Glowing: true
    Actions:
      - "[DEPOSIT] 500"

  DepositButton2:
    Material: "EMERALD"
    Amount: 1
    Slot: 16
    Displayname: "&8&l[&9&lDEPOSIT&8&l] &f25%"
    Lore:
      - ""
      - "&7Deposit &a25% &7of the money in your bank."
      - "&8Taxes with 25%: &f%bankplus_calculate_deposit_taxes_percentage_25%"
      - ""
    Glowing: true
    Actions:
      - "[DEPOSIT] 25%"

  DepositButton3:
    Material: "EMERALD"
    Amount: 1
    Slot: 25
    Displayname: "&8&l[&9&lDEPOSIT&8&l] &f50%"
    Lore:
      - ""
      - "&7Deposit &a50% &7of the money in your bank."
      - "&8Taxes with 50%: &f%bankplus_calculate_deposit_taxes_percentage_25%"
      - ""
    Glowing: true
    Actions:
      - "[DEPOSIT] 50%"

  DepositButton4:
    Material: "EMERALD"
    Amount: 1
    Slot: 26
    Displayname: "&8&l[&9&lDEPOSIT&8&l] &fALL"
    Lore:
      - ""
      - "&7Deposit &aall &7your the in your bank."
      - "&8Taxes with all money: &f%bankplus_calculate_deposit_taxes_percentage_100%"
      - ""
    Glowing: true
    Actions:
      - "[DEPOSIT] 100%"

  DepositButton5:
    Material: "EMERALD"
    Amount: 1
    Slot: 34
    Displayname: "&8&l[&9&lDEPOSIT&8&l] &fCUSTOM"
    Lore:
      - ""
      - "&7Deposit a &acustom &7amount in your bank &a&nthrough chat&7."
      - ""
    Glowing: true
    Actions:
      - "[DEPOSIT] CUSTOM"
```

## **GUI Heads**
From the version `2.0`, you can now use Custom-Heads on the GUI of the Bank, these are the methods:

`Material: HEAD-%PLAYER%` This will return the head of the player that is opening the GUI.

`Material: HEAD[playerName]` This will return the head of the player choosen between `[]`.

`Material: HEAD-<textureValue>` You can use custom heads from the website [Minecraft-Heads](https://minecraft-heads.com/custom-heads/search?searchword=), search your favourite head, click on it, and while scrolling down you will be able to see a part, called `Others`.
In this part, you will need to copy the `Key-Value`, and put it like that: `"HEAD-<key>"`

Once you did that, you're done! You will be able to see your custom head!

  
## **Item actions**
![image](https://user-images.githubusercontent.com/74119488/229479125-e23f405d-760e-4348-973c-31efe34a4693.png)

The item actions are now updated and they are much more `flexible` and allows you to execute `more than 1 action per click`!
You can have a list of all possible actions in this screenshot.

If you are still using the old format, i strongly advice to update them to that style, to avoid problems and increase the performance.
BankPlus will **still accept** the old format but it will be a bit **slower** and may cause **problems**.

Examples of actions:

![image](https://user-images.githubusercontent.com/74119488/229480090-41a601ac-08cd-4644-bde9-c40e33340af3.png)
![image](https://user-images.githubusercontent.com/74119488/229480129-d7af5aa1-830a-48f5-ad83-fbb1b0c84926.png)
![image](https://user-images.githubusercontent.com/74119488/229480187-18d2371c-c995-40cd-8fec-0b70e034ae76.png)
![image](https://user-images.githubusercontent.com/74119488/229480222-f1444634-4f7f-4d34-9029-10e629546a6f.png)


## **How to upgrade the actions to the new format?**

If your old action looks like this:

![image](https://github.com/Pulsih/BankPlus/assets/74119488/f9a8da0b-2b9a-47b4-9c83-16243fe0c345)
  
  
All you have to do is:

- Rename `Action:` with `Actions:`

![image](https://github.com/Pulsih/BankPlus/assets/74119488/aaf22c3e-4e56-42c9-ab43-13cfc4e592c0)


- Get rid of all the lines under "Actions"

![image](https://github.com/Pulsih/BankPlus/assets/74119488/b5299796-91fe-4f15-a13c-41ae0e36e63c)

- And now replace your action (in this example "Withdraw") with the new format style!
  
![image](https://github.com/Pulsih/BankPlus/assets/74119488/4c090acf-1c7f-4e84-b76d-b7b5815f360f)


And you are done! To see the full list of available actions check [Item Actions](https://github.com/Pulsih/BankPlus/wiki/Bank-Config#item-actions).