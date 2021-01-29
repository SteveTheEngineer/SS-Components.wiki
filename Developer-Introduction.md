# Developer Introduction
Welcome to the developer introduction of the Steve's Series | Components! If you want to make an add-on plugin for Steve's Series | Components, you're definitely in the right place! The API of Steve's Series | Components is very flexible, however if you don't need any advanced features, it is also easy to use and understand.

# Prerequisites
Make sure to read the whole [User Introduction](https://github.com/SteveTheEngineer/SS-Components/wiki/User-Introduction) page. This will be essential for making and debugging your add-on plugins!

# Components
There aren't any limitations to what a component can be, but there are some builtin classes and interfaces to assist your development. There are 2 builtin component bases in Steve's Series | Components, and some interfaces to standardize some component functions. They are described later in this introduction. Also keep in mind that ALL components MUST have a ComponentLocation constructor. After you have your component you have to register it using `ComponentLocation#register(Plugin plugin, String id, Class<? extends Component> componentClass)`. Keep in mind that the register method should ONLY EVER be called in the onLoad method of your plugin. Don't forget to add SS-Components to the dependencies of your plugin!

# Block Components
Block component is one of the 2 builtin component bases in Steve's Series | Components. A block component is a component that, well, represents a block. The block components are really easy to create:
```java
public class MyComponent extends BlockComponent {
    public MyComponent(ComponentLocation location) {
        super(location, Material.DIAMOND_BLOCK);
    }
}
```

# Map Components
Map component is, well, the second one. They are more complicated than the block components, as you also have to render the image and handle interactions.
```java
public class MyComponent extends MapComponent {
    private boolean state = false;

    public MyComponent(ComponentLocation location) {
        super(location);
        MyComponent self = this;
        this.setMap(new CustomMap() {
            @Override
            public void render(Player player, MapData data, CustomMapCanvas canvas) {
                canvas.clearAll(self.state ? MapColor.COLOR_LIGHT_GREEN.withLightness(Lightness.LIGHTEST) : MapColor.FIRE.withLightness(Lightness.LIGHTEST));
            }

            @Override
            public void onClick(Player player, MapData data, MapClickType type, int x, int y, float rawX, float rawY) {
                if(GridInventory.isInside(x, y, 31, 31, 64, 64)) { // I suggest using Steve's Series | Inventory GUI Library for this purpose
                    self.state = !self.state;
                    data.rerender();
                }
            }
        });
    }
}
```

# Configurable Components
To make your component configurable through the component modification GUI, implement the interface ConfigurableComponent in your class, like this:
```java
public class MyComponent extends BlockComponent implements ConfigurableComponent {
    public MyComponent(ComponentLocation location) {
        super(location, Material.DIAMOND_BLOCK);
    }

    private final List<ConfigurationElement> configuration = Arrays.asList(new BooleanConfigurationElement("State", () -> this.state, state -> this.state = state));
    @Override
    public Collection<ConfigurationElement> getConfiguration() {
        return this.configuration;
    }
}
```
You can find all builtin configuration elements [here](https://github.com/SteveTheEngineer/SS-Components/tree/master/src/main/java/me/ste/stevesseries/components/component/configuration/element/builtin)

# Activatable Components
Activatable components are components that, well, can be activated. this is how it's done. This is also an example of using writeToJson and readFromJson:
```java
public class MyComponent extends BlockComponent implements ActivatableComponent {
    private boolean activated = false;

    public MyComponent(ComponentLocation location) {
        super(location, Material.DIAMOND_BLOCK);
    }

    @Override
    public void writeToJson(JsonObject object) {
        super.writeToJson(object); // ALWAYS call the super method of the method you're overriding, especially in classes that extend MapComponent

        object.addProperty("activated", this.activated);
    }

    @Override
    public void readFromJson(JsonObject object) {
        super.readFromJson(object);

        this.activated = object.get("activated").getAsBoolean();
    }

    @Override
    public void setActivated(boolean activated) {
        this.activated = activated;
    }

    @Override
    public boolean isActivated() {
        return this.activated;
    }
}
```

# The End
This is the end of the introduction. There's actually nothing much else to it. For additional help check out the [javadoc](https://jenkins.stev.gq/job/SS-Components/javadoc/index.html) or the [source code](https://github.com/SteveTheEngineer/SS-Components)