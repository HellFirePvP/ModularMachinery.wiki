NBT Tags, if present, hold significant information about an item that you might need to check against when using an item as input OR set a specific NBT tag on an item output. NBT Tags can be insanely complex and recursive. Maybe you just need to check if a specific value is present or if a number in the NBT tag is inside a specific range. So most of the tag might be unnecessary to check at all.

**Checking or setting the NBT-tag is not visible to the user!** So keep that in mind when thinking about complex checks that are not obvious.


You can get the nbt-tag of the itemstack you're currently holding with /mm-hand. The message sent back to you in chat will also be copied to your clipboard (if possible) in the expected JSON format.

NBT checks are lazy-checks so the mod will only check if the NBT data you specified is at least present/acceptable. The mod ignores additional tags/entries on the itemstack. The NBT-tag to check is defined as JSON in an item input/output definition with the tag "nbt" (examples down below).

When defining a String in the NBT tag you can also define it as a [regular expression](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html) instead of just the plain string you want to match against. (Be careful what you define here, as it is not only used to match the string against the string on the itemstack, but also set on the itemstack for the preview in JEI!)

When defining a number in the NBT tag you can prefix that number directly with "<", "<=", "==", "=>" or ">" so you're not directly checking if the number specified is equal to the number on the itemstack, but is less, less & equal, equal, greater & equal or greater than the number on the itemstack.


Example #1:

        [...]
        {
            "type": "item",
            "io-type": "input",
            "item": "forge:bucketfilled",
            "amount": 1,
            "nbt": {
                "FluidName": "ic2uu_matter",
                "Amount": ">=1000"
            }
        },
        [...]

The input will only be successful if the item is a forge bucket with 1000 or more mb of 'ic2uu_matter' in it.

Example #2:

        [...]
        {
            "type": "item",
            "io-type": "input",
            "item": "forge:bucketfilled",
            "amount": 1,
            "nbt": {
                "FluidName": "^.*water.*$",
                "Amount": "1000"
            }
        },
        [...]

This will now only accept if the item in question is a forge-bucket with exactly 1000mb of _some fluid that contains 'water' in its name_. Defining neither one of the number-comparison methods (<, <=, ==, >=, >) means it'll always mean the same as an exact-match (==). However, Defining "^.*water.*$" as FluidName will also set that as FluidName for JEI recipe previews, which will (not surprisingly) mess up the rendering. _As of Version 1.4 there will be a "nbt-display" tag where a NBT-tag to 'set' on input-stacks can be defined that will be used instead of "nbt" for previews._

Example #3:

        [...]
        {
            "type": "item",
            "io-type": "input",
            "item": "forge:bucketfilled",
            "amount": 1,
            "nbt": {
                "SomeWeirdTagName": {
                    "SomeWeirdNumber": ">5000",
                    "SomeWeirdList": [
                        "AListEntry"
                    ]
                }
            }
        },
        [...]

This kind of NBT matching can be applied as deep and complex as it needs to be. For the item in Example #3 to be accepted, it needs to be a forge-bucket, has to have a NBTTagCompound at 'SomeWeirdTagName'. In that NBTTagCompound there needs to be a integer number at the key 'SomeWeirdNumber' which has to be bigger than 5000. Additionally, there needs to be a String-List at key 'SomeWeirdList' that has _at least_ 1 entry which is called 'AListEntry'.

Example #4:

        [...]
        {
            "type": "item",
            "io-type": "output",
            "item": "forge:bucketfilled",
            "amount": 1,
            "nbt": {
                "FluidName": "ic2uu_matter",
                "Amount": "1000"
            }
        },
        [...]

The output is more straight-forward since there is no matching being done, only setting the NBT-tag. So whatever you define in the 'nbt' in the item output will be applied to the output stack.

If something is unclear - since this indeed can be complex - you can also ask on AstralSorcery/ModularMachinery's discord: [Discord-Invite-Link](https://discord.gg/q37VRcT)