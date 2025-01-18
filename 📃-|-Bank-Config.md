> [!TIP]
> You can create as many banks as you want to create a multiple bank system, to do that just clone the [default bank file](https://github.com/Pulsih/BankPlus/blob/main/src/main/resources/banks/bankplus_main_gui_base_file.yml) in the same `banks folder` and change its name to what you prefer.
>
> Check also the [extra features](https://github.com/Pulsih/BankPlus/wiki/%F0%9F%93%83-%7C-Bank-Config#extra-features) section to use the full potential of bankplus's bank configuration.

**Bankplus's main bank file is self-explanatory, here you can find few little advices.**

# Bank Settings
The settings of the bank allows you to **easily manage** who can access the bank, using the **access permission** and **changing the style** of the item shown in the multiple banks GUI (If enabling the multiple-banks feature in `multiple-banks.yml`)

# Bank Levels
The bank levels are a way to bring players **bank upgrades**, they can change all sort of properties based on the bank level of the player.

> [!TIP]
> To create new levels, copy and paste an already existing level and rename it to an higher level number, the levels don't necessarily have to be in order, but **you must not have gaps between levels** (Example: Available levels: 1, 2, 3 and 5, missing 4 -> Invalid level configuration).

# GUI Items
The GUI items are the items **shown in the inventory** when opening the bank, you can customize them with a lot of possible configurations.

- `Material` | _The material of the item._
- `Amount` | _The item amount in that slot._
- `Displayname` | _The displayname of the item_
- `Slot` | _The slot of the inventory where the item will be placed._
- `CustomModelData` | _Apply the selected custom model data to the item._
- `Lore` | _The lore of the item._
- `Glowing` | _Choose if making the item glow or not._
- `Actions` | _The actions list to run when the player clicks on the item (There is no limit to the actions)._
- `ItemFlags` | _The item flags to add to the item._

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