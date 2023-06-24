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

![image](https://user-images.githubusercontent.com/74119488/229479125-e23f405d-760e-4348-973c-31efe34a4693.png)

The item actions are now updated and they are much more `flexible` and allow you to execute `more than 1 action per click`!
You can have a list of all possible actions in this screenshot.

If you are still using the old format, i strongly advice to update them to that style, to avoid problems and increase the performance.
BankPlus will **still accept** the old format but it will be a bit **slower** and may cause **problems**.

**THIS IS ONLY FOR THE USERS THAT ARE USING THE ALPHA VERSION THAT YOU WILL FIND IN MY DISCORD, IF YOU ARE NOT USING AN ALPHA VERSION DO NOT UPDATE YOUR ACTIONS!**

Examples of actions:

![image](https://user-images.githubusercontent.com/74119488/229480090-41a601ac-08cd-4644-bde9-c40e33340af3.png)
![image](https://user-images.githubusercontent.com/74119488/229480129-d7af5aa1-830a-48f5-ad83-fbb1b0c84926.png)
![image](https://user-images.githubusercontent.com/74119488/229480187-18d2371c-c995-40cd-8fec-0b70e034ae76.png)
![image](https://user-images.githubusercontent.com/74119488/229480222-f1444634-4f7f-4d34-9029-10e629546a6f.png)


***

## GUI Heads

From the version `2.0`, you can now use Custom-Heads on the GUI of the Bank, these are the methods:

`Material: HEAD-%player_name%` This will return the head of the player that is opening the GUI.

`Material: HEAD[ThePlayerName]` This will return the head of the player choosen between `[]`.

`Material: HEAD-<textureValue>` You can use custom heads from the website [Minecraft-Heads](https://minecraft-heads.com/custom-heads/search?searchword=), search your favourite head, click on it, and while scrolling down you will be able to see a part, called `Others`.
In this part, you will need to copy the `Key-Value`, and put it like that: `"HEAD-<key>"`

Once you did that, you're done! You will be able to see your custom head!

***
