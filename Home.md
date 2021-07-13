# Welcome to the BankPlus wiki!

# **Basics**
This plugin is an Economy Plugin, that works like banks in real life! You can `deposit` money in your bank and `withdraw` them later, you have a lot of more `custom features` like `interest`, `sounds`, `messages editable` and `GUI's`


# **GUI**

The GUI support `Placeholders` in __lore__ and __displayname__.

In case you don't have PlaceholderAPI installed
You can use Local placeholders:
`%player_name%` -> Return the player name.

`%balance%` -> Return player balance.

`%balance_formatted%` -> Return player balance formatted.

`%balance_formatted_long%` -> Return player balance formatted without decimals.

`%interest_cooldown%` -> Return the interest cooldown.


***

## **GUI Options**

`Enabled: true`
If this option is __Enabled__ (`true`), typing /bank will open this gui, istead of sending the `Balance` message.

`Title: &a&lGui Bank`
This is the title that will be __displayed__ in the GUI.

`Lines: 3`
Lines are the lines of the GUI, `3` means that the gui will have __3 lines__, (`27 spaces`).

`Update-Delay: 1`
The update delay is the __delay__ where the gui will be updated, you can put the delay to `0` to disable this option.

***

## **GUI Filler**

The filler is divided in more parts:


`Filler.Enabled: true`
This will enabled the __GUI Filler__, the GUI Filler is a features that will `automatically fill` the GUI with the material given in the config.

`Filler.Material: "WHITE_STAINED_GLASS_PANE"` This is the filler-material, the material that will be placed in the GUI.

`Filler.DisplayName: "&6"` The displayname of the item, `&6` means that the displayname is __empty__

`Filler.Glowing: false` If setted on __true__ all of filler items will start glownig.

***

## **GUI Items**

`Material`
The __Type__ of the item placed in the GUI.

`DisplayName`
The Name of the item placed in the GUI.

`Slot`
The slot where the item will be placed in the GUI.

`Lore`
The lore of the item, the lore can also be removed in case you don't want it.

`Glowing`
Set if the item will glow or not.

***

## **Item Actions**

`Action.Action-Type`
The action types must be `WITHDRAW` or `DEPOSIT`.

`Action.Amount`
Is the amount of the `Actions.Action-Type`, you can choose between a `Number`, `HALF`, `ALL` and `CUSTOM`.

`Number` must be a number, like 500.
`HALF` means half of your money, this action is automatic.
`ALL` means all of your money, this action is automatic.
`CUSTOM` will close the GUI, and will let the player deposit / withdraw a custom-amount, by typing in chat a number.

***

## GUI Heads

From the version `2.0`, you can now use Custom-Heads on the GUI of the Bank, these are the methods:

`Material: HEAD-%PLAYER%` This will return the head of the player that is opening the GUI.

`Material: HEAD[ThePlayerName]` This will return the head of the player choosen between `[]`.

`Material: HEAD-<textureData,textureSignature>` This is the harder method, you can do it by selecting and uploading a custom skin, with the head that you want use, for example you can download a skin on [NameMC](https://it.namemc.com/) and upload it on [MineSkin](https://mineskin.org/), once uploaded, you will be able to see 2 long [values](https://imgur.com/Odt4E3Q).

In the config, you will need to take these 2 values, and put them in this order: `HEAD-<textureData,textureSignature>`, don't add spaces, and anything else.

Once you did that, your done! You will be able to see your custom ![head](https://imgur.com/RU0Y04M)!

***
