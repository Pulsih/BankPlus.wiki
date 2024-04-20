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

</details>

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

## Extra Features