### Before starting

This mod can be **very dangerous**, so you need permissions to work with it. You can give permissions yourself using the command `/cheats on` or adding the permission `khanx.wand` to the permission file.

The mod also include a setting file on "*..\Steam\steamapps\workshop\content\366090\1934173369*" which can be modified to disable the security of the mod, increase the default max amount of blocks or change the speed of work of the mod.

If the security is enabled, the mod will not work with blocks that the user is not supposed to be able to have, for example water or banner.

The setting file looks like:

`
{
	"default_limit": 100000,
	"speed": 750,
	"security": true
}
`
Note: To disable the security change the word "true" to "false" using a text editor.

### Making selections
An area is like 3D rectangle. In AdvancedWand, you select the region that you want by setting two points of an area.

![](http://wiki.sk89q.com/w/content/d/dc/Cuboid.png)

#### How do you choose the two points?

* Left and right click blocks while holding a bronze axe
* Stand somewhere and type //pos1 and //pos2

**Note**: Remember to activate the wand before using `//wand`



### Wand Commands:

<> <- Variable set by the player

[] <- Optional

|Command|Description|Default arguments|
|---|---|---|
| `//wand` | Activate or deactivate the wand |-|
| `//pos1` | Set the corner1 on your position |-|
| `//pos2` | Set the corner2 on your position |-|
--- 
|Command|Description|Default arguments|
|---|---|---|
| `//set [<block>]` | Set ALL the blocks on the selected area to the selected *block* | Set to air all the blocks |
| `//replace <block1> [<block2>]`| Replace the *block1* with *block2* on the selected area | Replace all the blocks that are **not air** with *block2* |
| `//wall <block1> [<block2>]` | Build walls on the selected region with *block1* and the inner region with *block2* | Build walls on the selected area with *block1* |
--- 
|Command|Description|Default arguments|
|---|---|---|
| `//move <number> [<direction>]` | Move the selected area *number* blocks on the selected direction | Move the selected area *number* blocks **forward** |
| `//rotate` | Rotate the selected area | - |
| `//copy` | Copy to the _clipboard_ the selected area. **Takes into account the position of the player when make a copy** |-|
| `//cut` | Copy to the _clipboard_ the selected area and remove the blocks of the selected area |-|
| `//paste [<name>]` | Paste from the _clipboard_ **Takes into account the position of the player when make a copy** | Paste the blueprint with the name _name_ |
| `//save <name>` | Create a blueprint with the name _name_ from the _clipboard_ |-|
--- 
|Command|Description|Default arguments|
|---|---|---|
| `//expand <number> [<direction>]` | Expand the selected area *number* blocks on the selected direction | Expand the selected area *number* blocks forward |
| `//contract <number> [<direction>] `| Contract the selected area *number* blocks on the selected direction | Contract the selected area *number* blocks forward |
--- 
|Command|Description|Default arguments|
|---|---|---|
|`//size`| It says the size of the selected area |-|
|`//info`| Show how many blocks there are of each type in the selected area |-|
|`//count <block>`| Count how many blocks are in the selected area |-|
--- 
|Command|Description|Default arguments|
|---|---|---|
| `//limit <number>` | Set the limit *number* of blocks that you can replace on a selected area |-|

**Note**: `<block>` can be the **name** of the block or the **id** of the block. For example: air = 0
