## Start Making The Structure!
Now that you have the Structure Template Generator placed and know how to interact with it, you can configure the generator to track your block placements.

### Tracking Block Placements and Removal
In the interface, there are two check boxes titled "Record block addition" and "Record block removal". If you want to make a structure completely above ground, you only need to check the first box. After checking the box and pressing "Esc" to exit the interface, you can start building. As an example, here is a structure being built using the "Record block addition" feature of the generator. A white outline will show for any block that is part of the structure.
(image)

A few things to note when making a structure above the ground:
* Make sure the structure you build is close to your origin. If you build it far away, it will be more difficult to pinpoint where the structure will spawn if you spawn it again.
* If a block is removed after being placed, it will be removed from the template. If "Record block removal" is checked, it will become an unnecessary Air block.
* The generator will continue to track your block placements and removals until you uncheck the options in the Structure Template Generator interface. Make sure you don't add stray blocks to your structure template!

### Exporting Your Structure Template
Once you are satisfied with your structure, go back into the interface and uncheck "Record block addition" and "Record block removal" To get your prefab, simply click the option "Selected -> Clipboard". Now the prefab file is copied into your clipboard, which you can subsequently save as its own document with the .prefab extension. Here is the resulting prefab for the structure shown above:
```
prefab
```