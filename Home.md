# Welcome to the BankPlus wiki!

# **Basics**
This plugin is an Economy Plugin, that works like banks in real life! You can `deposit` money in your bank and `withdraw` them later, you have a lot of more `custom features` like `interest`, `sounds`, `messages editable` and `GUI's`


# **GUI**

***

## **GUI Options**

### `Enabled: true`
If this option is __Enabled__ (`true`), typing /bank will open this gui, istead of sending the `Balance` message.


### `Title: &a&lGui Bank`
This is the title that will be __displayed__ in the GUI.


### `Lines: 3`
Lines are the lines of the GUI, `3` means that the gui will have __3 lines__, (`27 spaces`).


### `Update-Delay: 1`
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

### `Material`
The __Type__ of the item placed in the GUI.

### `DisplayName`
The Name of the item placed in the GUI.

### `Slot`
The slot where the item will be placed in the GUI.

### `Lore`
The lore of the item, the lore can also be removed in case you don't want it.

### `Glowing`
Set if the item will glow or not.

***

## **Items Actions**

### `Action.Action-Type`
The action types must be `WITHDRAW` or `DEPOSIT`.

### `Action.Amount`
Is the amount of the `Actions.Action-Type`, you can choose between a `Number`, `HALF`, `ALL` and `CUSTOM`.

The `Number` must be a number, like 500, Example:
`Action:
   Action-Type: "WITHDRAW"
   Amount: 500`

This section will withdraw 500 Money when clicking the item.

The amount `HALF` means half of your money, this action is automatic.
The amount `ALL` means all of your money, this action is automatic.

The amount `CUSTOM`, will close the GUI, and will let the player deposit / withdraw a custom-amount, by typing in chat a number.

***
