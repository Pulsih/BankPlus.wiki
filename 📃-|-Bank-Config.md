> [!TIP]
> You can create as many banks as you want to create a multiple bank system, to do that just clone the [default bank file](https://github.com/Pulsih/BankPlus/blob/main/src/main/resources/banks/bankplus_main_gui_base_file.yml) in the same `banks folder` and change its name to what you prefer.
>
> Check also the [extra features](https://github.com/Pulsih/BankPlus/wiki/%F0%9F%93%83-%7C-Bank-Config#extra-features) section to use the full potential of bankplus's bank configuration.


# Bank GUI Configuration
```yaml
# If you want to know more about bank guis: https://github.com/Pulsih/BankPlus/wiki/Bank-Config
Title: "&a&lBANK" <*>
Lines: 5
Update-Delay: 10 #In ticks, put 0 to disable
Filler:
  Enabled: true
  Material: "WHITE_STAINED_GLASS_PANE"
  Glowing: false
```

> [!NOTE]
> `<*>` means that the config must contains that path.

These are the first settings for the GUI bank. If you are not using the GUI module, these settings will simply be skipped.

<details>
  <summary>Show explanation</summary>

- `Title` | _The title displayed when opening the GUI._
- `Lines` | _How many lines should the inventory have._
- `Update-Delay` | _The refresh rate of the items in the GUI in ticks (20 ticks = 1 second), you can put 0 to disable this feature._
- `Filler.Enabled` | _Enable or not the filler feature (Automatically fill the empty slots in the GUI)._
- `Filler.Material` | _The material of the filler item._
- `Filler.Glowing` | _Make all the filler items glowing._

</details>

# Bank Settings
```yaml
# If the settings are not specified and the multiple
# bank module is enabled, the plugin will use the
# default item format to show the bank.
Settings:
  # The permission needed to open the bank, remove
  # or put "" to make it accessible to everyone.
  Permission: "bankplus.use"

  # Enable this setting to allow players to receive
  # interest even if they cannot access the
  # bank (useful with servers that access the bank
  # only from the force command cmd)
  Give-Interest-If-Not-Available: false

  # This is the item that will be showed up in the
  # banks-gui if the multiple-banks module is enabled.
  #
  # You can also use heads and placeholders.
  BanksGuiItem:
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
```

The settings of the bank allows you to **easily manage** who can access the bank, using the **access permission** and **changing the style** of the item shown in the multiple banks GUI (If enabling the multiple-banks feature in `multiple-banks.yml`)

<details>
  <summary>Show explanation</summary>

- `Permission` | _The permission that a player needs to have to access this bank (With /bank or /bank open)_
- `Give-Interest-If-Not-Available` | _Normally, if a player can't access a bank, it also won't receive interest from it, enabling this option will make the player receive interest from a bank even if he can't access it._
- `BanksGuiItem.Available` | _This is the item shown in the multiple banks GUI when that bank is accessible by the player._
- `BanksGuiItem.Unavailable` | _This is the item shown in the multiple banks GUI when that bank is not accessible by the player._

</details>


# Bank Levels
```yaml
# These are the bank levels, you can upgrade a bank
# by running the command /bank upgrade <bank> or by
# using the action in the gui "Upgrade".
#
# If the levels section isn't specified, the bank will
# have no upgrades and will use the default values set
# in the config.yml
Levels:
  # This must be a number an indicates the bank level.
  1: # 1 Is the default level, it can't be lower than 1.
    Capacity: "50000"
    Interest: "5%"
    Offline-Interest: "2%"
  2:
    # The cost that a player will need to
    # pay to upgrade the bank to level 2.
    Cost: "5000" <*>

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

    # The max amount that a player can receive in interest.
    # Max-Interest-Amount: 10000
  3:
    Cost: "10000" <*>
    Required-Items: "DIAMOND-4,EMERALD-2"
    Remove-Required-Items: true
    Capacity: "200000"
    Interest: "20%"
    Offline-Interest: "10%"
```

The bank levels are a way to bring players **bank upgrades**, they can change **interest rate** and **bank capacity** based on the bank level of the player.

> [!TIP]
> To create new levels, copy and paste an already existing level and rename it to an higher level number, the levels don't necessarily have to be in order, but you must not have gaps between levels (example, level 3 and 5 but missing 4).

<details>
  <summary>Show explanation</summary>

- `Cost` | _The money required for that bank level._
- `Required-Items` | _The items needed for that bank level (You can also remove that to not require any items)._
- `Remove-Required-Items` | _Choose if removing the required items when upgrading or not._
- `Capacity` | _The new capacity of the bank for that level (If not specified, will use the one set in the config.yml)._
- `Interest` | _The new interest of the bank for that level (If not specified, will use the one set in the config.yml)._
- `Offline-Interest` | _The new offline interest of the bank for that level (If not specified, will use the one set in the config.yml)._
- `Max-Interest-Amount` | _The max amount that a player can receive in online/offline interest (If not specified, will use the one set in the config.yml)._

</details>

# GUI Items
```yaml
Items:
  # You can add as many items as you want.
  WithdrawButton1:
    Material: "EMERALD" 
    Amount: 1
    Displayname: "&8&l[&a&lWITHDRAW&8&l] &f500$" <*>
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
    ItemFlags:
      - "HIDE_ENCHANTS"
```

The GUI items are the items **shown in the inventory** when opening the bank, you can customize them with a lot of possible configurations.

<details>
  <summary>Show explanation</summary>

- `Material` | _The material of the item._
- `Amount` | _The item amount in that slot._
- `Displayname` | _The displayname of the item_
- `Slot` | _The slot of the inventory where the item will be placed._
- `CustomModelData` | _Apply the selected custom model data to the item._
- `Lore` | _The lore of the item._
- `Glowing` | _Choose if making the item glow or not._
- `Actions` | _The actions list to run when the player clicks on the item (There is no limit to the actions)._
- `ItemFlags` | _The item flags to add to the item._
</details>


# **How to upgrade the actions to the new format?**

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

# Extra Features
The GUI items have **3 more extra features** to increase the customization even more.

### 1. Head Material
From the version **2.0**, you can now use custom heads as item material, you will be able to use **3 different methods**:

1. `Material: HEAD-%PLAYER%` | _Shows the head of the player that is opening the bank._
2. `Material: HEAD[playerName]` | _Shows the head of the player "playerName" (Needs to be specified between [])._
3. `Material: HEAD-<textureValue>` | _Showsh the head of the selected textureValue._

> [!NOTE]
> What is a textureValue?
>
> You can find texture values from the website [Minecraft-Heads](https://minecraft-heads.com/custom-heads/search?searchword=), search your favourite head, select it, scroll down till you see a field called **For Developers:**, search the field **Value**, copy and paste it between <>.
> ![image](https://github.com/Pulsih/BankPlus/assets/74119488/8e32d334-4b50-4292-bd0b-0af0e58d3bba)

***

### 2. Item Lore Based on Level
If you saw this particular GUI item in the config:
<details>
  <summary>Upgrade Item</summary>

```yaml
Upgrade:
    Material: "DIAMOND"
    Amount: 1
    Slot: 32
    Displayname: "&8&l[&a&lUPGRADE &9&lBANK&8&l]"
    Lore:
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
```

</details>

You will have noticed that the Lore use a different format unlike the other items.

This lore **changes** based on the **player bank level**: **Default** is the lore displayed by default **if no other levels are specified**.

In this default example, the player will always see the Default lore, till he reach level **3** with the bank.

You can use this trick with all the other items.

***

### 3. Multiple Item Slots
If you want to **place** an item in **more slots at the same time**, without having to copy and paste it in the config, you can use this useful trick.

In the **Slot** field, instead of specifying just a number (example: **Slot: 2**) you can use this format:

```yaml
Slot:
  - 1
  - 2
  - 3
```

And the item will be cloned on all 3 slots.