The API will free our path in the creation of a custom gauge. Let's start to see how to create a new gauge.
Note that we will commonly refer to the gauges as "panels", as that's how they're named in code by create.

## Step 1. Creating the panel behaviour
`extra_gauges` adds a new class `AbstractPanelBehaviour` which is basically what you're gonna play with for the rest of your modding experience here.
Start creating a new class extending `AbstractPanelBehaviour`
```java
public class MyPanelBehaviour extends AbstractPanelBehaviour {
    public MyPanelBehaviour(PanelType<?> type, FactoryPanelBlockEntity be, FactoryPanelBlock.PanelSlot slot) {
        super(valueBoxTransform, type, be, slot);
    }

    /**
     * Adds new connections to the panel. See more in {@link PanelConnection}
     * */
    @Override
    public void addConnections(PanelConnectionBuilder builder) {
// We will talk about connection in a dedicated wiki page
    }

    /**
     * @return The item associated with this behavior. Used for drops and more.
     * */
    @Override
    public Item getItem() {
        return YOUR_CUSTOM_ITEM;
    }

    /**
     * @return the model for your custom gauge. Will automatically be used for rendering.
     * */
    @Override
    public PartialModel getModel(FactoryPanelBlock.PanelState panelState, FactoryPanelBlock.PanelType panelType) {
        return YOUR_CUSTOM_MODEL;
    }
}
```

## Step 2. Registering the Panel
`extra_gauges` adds a new regitry `net.liukrast.eg.api.GaugeRegistry#PANEL_REGISTRY` which will be used to register a custom panel.
It will register objects of type `PanelType<?>`. Each panel type allows:
- The initialization of a panel behaviour instance
- The access to the panel behaviour class
You can register a custom panel in the same way you would register any other object

```java
    public static final DeferredRegister<PanelType<?>> PANELS = DeferredRegister.create(GaugeRegistry.PANEL_REGISTRY, YourMod.MOD_ID);
    public static final DeferredHolder<PanelType<?>, PanelType<MyPanelBehaviour>> YOUR_PANEL = PANELS.register("my_panel", () -> new PanelType<>(MyPanelBehaviour::new, MyPanelBehaviour.class));
```
## Step 3. Registering the Panel Item
The mod doesn't add any new blocks. Instead, it only adds new gauge information to already existing factory gauges so that they can behave differently.
Due to that, we only need to register a new item
```java
    public static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(YourMod.MOD_ID);
    public static final DeferredItem<PanelBlockItem> YOUR_GAUGE = ITEMS.register("your_gauge", () -> new PanelBlockItem(RegisterPanels.YOUR_PANEL::get, new Item.Properties()));
```
Done that, you're pretty much done registering the new gauge. Let's get into the [behaviour class and understand it's functionalities](https://github.com/LIUKRAST/CreateExtraGauges/wiki/The-AbstractPanel-Behaviour-and-his-childs)