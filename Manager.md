# Manager

The manager is the main hub for all your editing. Here you can select the platform,
slot, and actual save you want to edit.

<img alt="Manager Overview" src="images/manager_overview.png"/>

## Sidebar

The sidebar on the left allows you to navigate to the different areas of editing.
You easily reach UI and JSON editing for your account data as well as the currently
selected save.

The use the JSON editor you have to enable the *Advance Mode* in the [Settings](Settings.md#Mode).

See the [Account](Account.md) and [Save](Save.md) sections for more details.

## Statusbar

The statusbar at the bottom of the screen shows you the currently selected save
path, slot, and save with some extra information like the last saved timestamp.

## Main Area

### Detected

Here you will see all automatically detected platforms. This includes default locations
of the available platforms on PC as well as the additional custom folders and the
currently selected directory.

You can change them via double-click, click on open icon or [Enter].

<!-- <img alt="Manager Platform" src="images/manager_platform.png" width="75%"/> -->

### Platform

Selected platform with an icon for easy identification and the directory/path it
uses.

### Slot

This list shows you every slot of you selected platform with a valid save. It is
the same list you have in-game but probably in a different order (game sorts by
*Last Save* but NomNom by default by *Slot Number*).

here you'll see all slots as you see them in-game as well.
it will show you the slot number, game, total play time, last save date and some action buttons.

you can delete, copy, move, and swap your slots. except for delete it will show you a window where you can select destination. you'll see which slots are already used and which are not.

<!-- <img alt="Manager Slot" src="images/manager_slot.png" width="75%"/> -->

The list also holds buttons to perform actions like copy to another slot. You then
get a little window where you can select the slot you want to copy to.

<!-- <img alt="Manager Slot" src="images/manager_copy.png" width="75%"/> -->

### Save

This last list contains the actual saves of the selected slot as well as related
backups of it.

<span style="color: grey;">With *Debug Mode* enabled, you will see the file name
of each entry.</span>

The *Synced* checkbox indicates the state of a save. As soon as you modify something
it gets unticked. *Incompatible* indicates just that and gives you a little icon
next to it if so, to tell you the reason for the incompatibility.

Last checkbox indicates a *Backup*. Backups are automatically created the first
time you modify a save (uses the *Synced* status mentioned above).

To restore a backup simply select it in the list and save it as usual. The backup
will automatically restored to its origin (auto/manual).

<!-- <img alt="Manager Save" src="images/manager_save.png" width="75%"/> -->
