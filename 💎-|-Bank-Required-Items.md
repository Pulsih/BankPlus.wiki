```yaml
...
  bankLevel:
    Required-Items:
      CustomDiamond:
        Material: "DIAMOND"
        Amount: 4
        Displayname: "<gold>Test Upgrade Diamond"
        Lore:
          - "<gray>A diamond created for showing how the custom upgrade item works :)."
      CustomEmerald:
        Material: "EMERALD"
        Amount: 2
        Displayname: "<gold>Test Upgrade Emerald"
        Lore:
          - "<gray>An emerald created for showing how the custom upgrade item works :)."
        Glowing: true

      NormalDiamond:
        Material: "DIAMOND"
        Amount: 2
    Remove-Required-Items: true/false
```

Required items are items that the player needs to have in the inventory to be able to upgrade the bank.

You can choose if **removing** or not the items once upgraded and also create **normal required items** or **custom required items**.

### Normal required items
```yaml
...
      Normal-Required-Item:
        Material: "ITEM_MATERIAL"
        Amount: a number
```

This is a normal required item, it means that, for example, if you use a DIAMOND material, the player will just need to have a **general diamond** in the inventory to upgrade.

### Custom required items
```yaml
...
      Custom-Required-Item:
        Material: "ITEM_MATERIAL"
        Amount: a number
        Displayname: "Custom item name"
        Lore:
          - "The lore of the item"
        Glowing: true/false
```

This is a custom required items, and can be obtained ONLY by using the command `/bankplus giveRequiredItems`.

This is usefull to create bank upgrades with special items that cannot be obtained normally in minecraft.

> [!NOTE]
> BankPlus also offers a short way to define **normal require items**:
> ```yaml
> Required-Items: "DIAMOND-2,EMERALD-2"
> ```
> Use `,` to separate more items, the format is `ITEM_MATERIAL-Amount`, in this case, the player needs 2 diamonds and emeralds.

