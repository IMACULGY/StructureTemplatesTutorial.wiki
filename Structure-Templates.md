## What are Structure Templates?
Simply put, a structure template is a structure that you can spawn in your world. The details of the structure are stored in a .prefab file. This is what a prefab file of a structure may look like:
```
{
    "StructureTemplate": {
    },
    "SpawnBlockRegions": {
        "regionsToFill": [
            { "blockType": "Core:stone", "region": { "min": [0, 5, 0], "size": [1, 1, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-1, 2, 1], "size": [3, 2, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-1, 8, 1], "size": [3, 1, 1]}},
            { "blockType": "Core:stone", "region": { "min": [0, 5, 1], "size": [1, 3, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-1, 1, 2], "size": [3, 9, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-2, 5, 3], "size": [5, 3, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-1, 1, 3], "size": [3, 4, 1]}},
            { "blockType": "Core:stone", "region": { "min": [-1, 8, 3], "size": [3, 2, 1]}}
        ]
    }
}
```
Though it may look confusing at first, it is actually quite simple to understand. Each line in the body of `"regionsToFill"` represents an area that needs to be filled with a block in order to fully construct the structure. The .prefab file of a structure can be exported for use in other modules like GooeysQuests.

The .prefab file shown above corresponds to a Moai/Easter Island head made out of stone blocks. Here is what it looks like in-game:
(image)
With the power of Structure Templates, multiple Moai Heads can be spawned without having to build each one seperately!
(image)

In the next pages of the tutorial, you will learn how to create a Structure Template in-game and have the structure generate on its own by using a spawner.

Next: Toolbox
