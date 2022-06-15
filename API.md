# Implementing the API

To implement the plugin you can either use maven:
```
<dependency>
	<groupId>com.github.DeveloperMxrlin</groupId>
	<artifactId>FileManager</artifactId>
	<version>VERSION</version>
</dependency>
```
Or you're using gradle:
```
dependencies {
	implementation 'com.github.DeveloperMxrlin:FileManager:VERSION'
}
```
For both methods you will have to add [JitPack](https://jitpack.io) to your repository.

# Core API

To use the CoreAPI, make sure to have [FileManager implemented](https://github.com/DeveloperMxrlin/FileManager/wiki/API#implementing-the-api).

After you have successfully implemented FileManager, implement `mxrlin.file.api.FileManagerAPI` to have access to every main function of the API. You can now add your own FileEditors, get the created Inventory for Files (or Directorys) or get the Data of the Player/UUID.

# Create own FileEditors

## ... using FileEditorHelper

### Step 1

To use this method, first of all you have to create a new class extending FileEditorHelper, and add the default methods coming with it.

Example:
```
public class FileEditorHelperShowcase extends FileEditorHelper {
    protected FileEditorHelperShowcase(String ending) {
        super(ending);
    }

    @Override
    protected InventoryProvider inventory(File file) {
        return null;
    }

    @Override
    protected Consumer<InventoryCloseEvent> closeInventory() {
        return null;
    }
}
```

### Step 2

Now, decide on what FileType that FileEditor should be opened, and change the `String ending` to your decision. (Found in the constructor)

Example:
```
protected FileEditorHelperShowcase() {
    super("json");
}
```

### Step 3

Now fill out the `protected InventoryProvider inventory(File file)` method by making ur own gui, or just use the default gui.

#### Default GUI

**Recommended** if you dont have much experience with [SmartInvs](https://www.spigotmc.org/resources/smartinvs-advanced-inventory-api.42835/ "Click to go to SmartInvs!")!

Use the included Method `mxrlin.file.api.FileEditorHelper#entriesToInventory()` for creating a default gui. That needs all the information of you and converts those informations into a InventoryProvider.

Example:
```
    @Override
    protected InventoryProvider inventory(File file) {

        ClickableItem[] items = new ClickableItem[15];
        for(int i = 0; i < items.length; i++){
            int finalI = i;
            items[i] = ClickableItem.of(new ItemStack(Material.STONE), inventoryClickEvent -> inventoryClickEvent.getWhoClicked().sendMessage("You just clicked the #" + finalI + " item of 15!"));
        }

        return entriesToInventory(items,
                ClickableItem.empty(new ItemStack(Material.PAPER)),
                new EntryCreator((entry, player) -> {
                    player.sendMessage("You typed \"" + entry + "\".");
                }),
                file,
                "FileEditorHelperShowcasePrefix");
    }
```

#### Own GUI

When doing your own GUI, I recommend looking at the [wiki of SmartInvs](https://minuskube.gitbook.io/smartinvs/).
Don't forget to add custom Searches (for the valid plugin) and entry creators if creating a Editor and not just a Watcher.

### Step 4

The already last step of that quite easy method is, adding a Consumer, telling what should happen on closing the inventory.
For example saving the file, or searching for the plugin the file is from.

**!!!** For being able to save the file, you will have to add a click listener on the items in [Step 3](https://github.com/DeveloperMxrlin/FileManager/wiki/API#step-3) and save it in the [Player Data](https://github.com/DeveloperMxrlin/FileManager/wiki/Player-Data), that you can get in the [Core API](https://github.com/DeveloperMxrlin/FileManager/wiki/API#core-api)

### Step 5

When launching the plugin you will just have to create an instance of your class and execute the method `addFileEditor()`

Example: 
```
        FileEditorHelperShowcase helperShowcase = new FileEditorHelperShowcase();
        helperShowcase.addFileEditor();
```

## ... using FileEditor

Create a new class and implement the interface `mxrlin.file.inventorys.editor.file.FileEditor`.

I recommend using this method only if you already have knowledge with SmartInvs, as you will have to create an entire Inventory from zero.







