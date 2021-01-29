# User Introduction
Welcome to the user introduction page of Steve's Series | Components! Steve's Series | Components is a plugin that was primarily made for RPG servers. It adds components to the game. A component can, in theory, be absolutely anything, but the components that you will primarily see will be map components and block components, as they are the 2 builtin component bases. So, you ask, as a server admin, what can you do with those? Well, you can do absolutely anything. You want a cool shop that uses in-world interaction? Or a door that opens by touching a fancy panel? This is exactly what this plugin is for!

# Simple Components Plugin
The Steve's Series | Simple Components plugin is intended for demonstrating the features of Steve's Series | Components, although it doesn't mean that it can't be used for production servers. [Get it here.](https://www.spigotmc.org/resources/steves-series-simple-components.88416/)

# Plugin Configuration
There is only one configuration file, "locale.yml". The documentation is inside the file itself. Also note that that file won't update automatically after you upgrade the plugin, so if a new locale entry has been added in the new version of the plugin, you'll have to manually add it to your locale.yml file! Nothing else in the plugin can be configured, although if you have any suggestions, feel free to post them on the [issue tracker](https://github.com/SteveTheEngineer/SS-Components/issues)

# Component Tool
The component tool has two functions: block selection and component creation. To create a component you need to simply right click the block you want to place the component on, and to select a block you need to left click the block you want to select. This is how you get a simple component tool:
```
/give @s minecraft:item_frame{PublicBukkitValues:{"ss-components:component_tool":1b}}
```
You might want to customize the item for easier distinction from regular item frames. Note that you have to have the `stevesseries.components.modify` permission to use the component tool.

# Component Locations
The component location is defined by it's block location and facing direction, so you can have up to 6 different components in one block. A thing you want to note is that while block components might not have an obvious direction, they still do have it, but their direction is not usually that important.

# Component Creation
When you right click on a block with a component tool, a GUI titled "Component Creation" will pop up. In the component creation GUI you have to choose which component you have to create. Note that the GUI actually has pages, you can find the next page and the previous page buttons at the bottom of the GUI. When you hover over a component, you'll see a few things, including: component display name, component owning plugin, component ID and component class. While these properties are usually not important, you still have to note that they are there and might be useful for some things. When you click on a component in the list, it will immediately get added into the world at the location of the item frame you've placed.

# Component Modification
The thing that you will do really often is modify the components. There isn't a specific way to open the component modification GUI of a component, although for block components the GUI is usually open by breaking the block in creative mode, and for map components it's usually opened by right clicking the front of the map while sneaking and in creative mode. These ways will also usually require you to have the permission `stevesseries.components.modify`, although it's better to check the plugin page of the plugin that owns the component you're working with to be sure! Once you've opened the component modification GUI, at the bottom you'll see the page buttons, the "Delete Component" button, the "Select Component" button and the information about the component itself. At the top of the GUI, that's the component configuration itself, the configuration elements. If the component cannot be configured, there won't be any configuration elements, but will be a message saying "This component cannot be configured". When you hover over a configuration element, you'll see a few things. The top line will usually say the name of the element, and it's value. Below the top line there will be the configuration element type, and at the bottom there will usually be the instructions how to change the value of that specific type of the element. That's all there is to the configuration elements. The "Delete Component" button deletes the component, and the "Select Component" button selects (stores) the location of the component for later use, it's usually used in the component configuration elements, where you bind a component to another component, for example you need to bind the door component to the door trigger component for it to control the door state.

# The /components Command
The /components command has 2 subcommands, /components selectedblock and /components selectedcomponent. When you type any of these commands by themselves, you'll get the currently selected block, or the currently selected component, depending on what subcommand you've used. Both of these subcommands have an optional argument, "deselect". If the deselect argument is present, the currently selected block or component will be deselected. The command requires the `stevesseries.components.command` permission. All players have it by default

# The End
That's all you need to know as a user of the plugin. Make sure to also check the pages of the plugins adding components that you use, as there might be specific features that don't belong to the Steve's Series | Components plugin itself!