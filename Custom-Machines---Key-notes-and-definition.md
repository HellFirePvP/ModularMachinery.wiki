In order to make a custom machine, its "components" have to be defined. The machine is 1 controller block in the "center" and the rest of the machinery is placed around it in a specific pattern. If the pattern is valid, the controller will then recognize that said machine was correctly assembled and will then perform crafting/processing of whatever kind of recipes you've made up for it (explaining how to make those in another wiki page).

A machine might need more than just its controller block and some specific blocks. Input and Output Buses for Items, Input and Output Hatches for fluids and an Energy Hatch to supply power are essential to interact with the machine as a whole in any way and are used to input items or fluids for specific recipes, provide power to run those recipes and then collect/drain items/fluids from the outputs after the recipe has been completed.

Including possible positions in your machine-complex for said Input/Output Buses/Hatches and Energy Hatches is required if you want to register recipes that require said inputs/outputs. For example, you can hardly have a recipe for a machine that requires 1 item as input, but the machine doesn't have any position where you could place a input bus to actually input any items. Same goes for the output bus; If you have recipes that produce items and you don't have an output bus on your machine, it can't process it because it has no place to output the items to. Same goes if (all) output bus(es) are full.


As an example for a proper machine definition, let's write up a JSON file for a centrifuge.
The centrifuge should:
- Take in up 1 item and produce up to 4 items out of it and potentially a fluid.
- It should only generate those outputs with a certain chance. (example: Let's say output-item 1 only with 50% chance, output 2 only with 25% chance and output 3 and 4 only with 10%)
- Need a certain amount of RF per processing-tick

So what do we need for our machine? At least 1 available position for an input bus, At least 1 available position for an output bus, 1 available position for a output hatch and at least 1 position for an energy hatch.
Along with that, we need a registry name for it (so the mod can identify it later) and we need a localized name (so it has a name the mod can display to the player).

From the absolutely necessary parts now to the 'optional' parts: The actual looks of the centrifuge and what blocks we want the player to place where in order to make it work.
Let's say for this example we want to make a 3x3x3 sized machine.
The bottom 3x3 layer will all be machine casings from Modular Machinery itself, which can either be machine casings OR input bus OR output bus OR output hatch OR energy hatch.
The middle 3x3 layer should be iron bars in all corners, water in the center, iron blocks on the edge-sides and on one of these edge sides, we'll want the user to place the controller; so the controller will later be the 0, 0, 0 "center" of our machine and we'll design the other blocks around that block.
The uppermost 3x3 layer will be again iron bars on all corners, iron blocks on the 4 edges and a glass block in the center.

Alright, now we got a solid idea of what our machine will look like: Bottom layer should be all kinds of input, output, energy buses/hatches or just machine casings however the player wants to arrange those, the middle layer and upper layer will be some sort of iron block funnel with iron bars reinforcing it, water as actual centrifuge solvent and glass above it so it doesn't splash out. The controller as central piece will be embedded in the middle layer instead of one of the iron blocks.

From that now we write down the JSON for the machine.
(Now this might seem a bit messy, but we're gonna make it a lot tidier with variables in the next chapter of the wiki!)


> {
>     test
> }