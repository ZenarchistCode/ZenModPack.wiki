_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenFixCarAttachmentGUI` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

# What is this?

I recommend leaving this on unless you run into issues with other mods.

Vanilla handling of GUIInventoryAttachmentsProps is not very robust.

I had to re-write it so that it doesn't spam crash log nullpointers and cause all kinds of in-game GUI issues when there's too many attachment categories added through .cpp's GUIInventoryAttachmentsProps.

This is the error I'd get whenever an object with cargo had an incompatible number of attachment categories (my mod fixes this):

```
NULL pointer to instance
Class:      'AttachmentCategoriesContainer'
Function: 'InitGhostSlots'
Stack trace:
scripts/5_Mission/gui\inventorynew\inherited\attachmentcategoriescontainer.c:388 Function InitGhostSlots
scripts/5_Mission/gui\inventorynew\inherited\attachmentcategoriescontainer.c:36 Function SetEntity
```