While writing up new machines and recipes is fine and all, you might want to import recipes from furnaces or related - That's what adapters are for. They convert recipes from given/defined recipes/machines and convert them over into a format ModularMachinery understands and adds them to the recipe pool of a given machine.

At the moment, adapters are still pretty primitive and non-customizable, but that's going to change. (at least i have plans for that...)

Currently available adapters:
- "minecraft:furnace" (Will convert all furnace recipes into ModularMachinery recipes, duration 160 ticks at 20 FE/t)

The syntax for the moment (v. 1.0) is as follows:

    {
        "machine": "machineregistryname",
        "adapter": "minecraft:furnace"
    }

Adapters must be defined in the same directory as recipes and have to have a file ending of **.adapter.json** !