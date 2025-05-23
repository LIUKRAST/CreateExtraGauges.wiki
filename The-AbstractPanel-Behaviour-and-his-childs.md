As already said in the registration page, the abstract panel behaviour class is basically the base for gauge creation.
If you're not familiar with Block Entity Behaviours, please check Create's documentation (if it exists)

Apart from it extending `FactoryPanelBehaviour` (which means it theoretically has all the features from the original factory behaviour), it also allow us to play a lot with connections, updates and so on.

First, there are other child classes of AbstractPanelBehaviour which might be useful: `ScrollPanelBehaviour`, `NumericalScrollPanelBehaviour` and `ScrollOptionPanelBehaviour`

These are the panel versions of the original versions of these same behaviours added by create, so I would recommend checking `ScrollValueBehaviour`, `KineticScrollValueBehaviour` and `ScrollOptionBehaviour`

Now, let's talk about all the methods which must be implemented when creating a panel behaviour

## addConnections
Connections are a pretty interesting topic. They look very similar to NeoForge/Forge Capabilities, but for panels.
A panel can specify which connections it provides, and other panels can then get the connection from the panel.
Words, words, let's make an example, so it is much clearer

```java
public void addConnections(PanelConnectionBuilder builder) {
  builder.put(PanelConnections.REDSTONE, () -> 15);
}
```

In this simple example, we see how we are registering a connection of type "REDSTONE" for our gauge which will always output 15.
The result is that other panel elements (Gauges and Redstone link) that read the redstone connection will get 15 from your custom gauge.
Very well! Your redstone links activated :D

Well, you probably don't want to always output 15, that's the reason why we are using a `Supplier<T>` as second argument of the method `put`
```java
builder.put(PanelConnections.REDSTONE, () -> myProperty);
```
Now, the other gauges will dinamically get the value of your variable `myProperty` in your panel class, and read it.

There are several different connections, lets talk about them
### FILTER (Type ItemStack)
It basically defines an ItemStack connection. It's the connection Factory Gauges provide.
This means factory gauges can read this connection from other panels and use the itemstack provided for craftings
### REDSTONE (Type Integer, limited from 0 to 15)
Defines an integer (but it's almost always used with just 0 and 15 as values) for a redstone signal. Used to export signal to redstone links, and to stop factory gauges from working.
Factory gauges will provide this connection with the satisftied variable (true -> 15, false -> 0) (the amount of items in the linked storage is equals or larged than the treshold)
### INTEGER (Type Integer, unlimited)
Defines a free integer value. It is used for integer operations (for example in integer gauges)
Factory gauges will provide this connection with the count variable (will basically count the amount of items in the linked storage)

You can read the connection of another gauge in any moment using the method `PanelConnections.getConnectionValue()`
**NOTE: A method getConnectionValue() is also present in AbstractPanelBehaviour. Though, this will only work with custom panels, not with default factory gauges.**
The method will return an Optional<T>. Let's make an example

```java
FactoryPanelBehaviour anotherBehaviour = //Some code to get another panel
Optional<Integer> redstoneSignal = PanelConnections.getConnectionValue(anotherBehaviour, PanelConnections.REDSTONE);
if(redstoneSignal.isPresent()) {
  int signalNonOptional = redstoneSignal.get();
  //Execute something with the value
}
```

You can also create your own custom connections. Although, it is recommended to not do this as it is better to provide all the connections in the main API mod so other mods can rely on that connection.
In case you still want to add a custom connection, you only need to create a variable for it.
```java
public static final PanelConnection<YourClass> YOUR_CONNECTION = new PanelConnection<>() {
  //Override the getColor method which we will talk about in a bit
}
```
BUT, if you also want to add it over the default factory gauge, you should use the `AddFactoryConnectionEvent`
```java
//[...]

@SubscribeEvent //Should listen to NeoForge EVENT BUS
public static void addFactoryConnection(AddFactoryConnectionEvent event) {
  event.addConnection()
}
```

Finally, before moving onto the next topic, when creating a `PanelConnection`, you must extend the method getColor(),
although, it is still pretty WIP. You can provide the connection line color based on the informations taken from the two connected gauges. See other examples for reference.

## getDisplayLinkComponent (Optional)
Gauges can export their data into display links. Unfortunately, limited by the `FilteringBehaviour` which `FactoryPanelBehaviour` extends, we must rely on the `IntAttached<MutableComponent>` return value. What does that mean? Your display link text must start with a number, and then your text.
I might work on this in the future, but since it is not a prior issue, we will get it another day.
You can, though, provide text based on your custom gauge data. I recommend checking the other built-in gauges for reference.

## shouldRenderBulb (Optional)
Returns whether the factory panel should or shouldn't render it's light bulb. Pretty straightforward, huh?

## getItem
Returns the item of your panel behaviour. It will then be used for drops, copying the stack when you middle-mouse-click

## getModel
Now here is where we get on cool stuff! Basically you can specify a model for your custom panel behaviour. It's a normal `PartialModel`, you can see some examples in the class `RegisterPartialModels` from extra gauges

## easyWrite & easyRead (Optional)
If you don't have familiarity with reading/writing nbt data in your block entity, you should check the block entity documentation before going in this section. It basically gives you not the source `CompoundTag` but the `CompoundTag` of that specific panel. What's the difference?
The Factory Panel Block can keep 4 panels in 4 positions, which will be saved in 4 separated NBT elements. These two methods simplify working with NBT in the panels. 
E.g.
```java
// With the normal read method we must get the paneltag before reading data
public void read(CompoundTag nbt, HolderLookup.Provider provider, boolean clientPacket) {
  CompoundTag panelTag = nbt.getCompound(CreateLang.asId(slot.name));
  if (panelTag.isEmpty()) {
    active = false;
    return;
  }
  myVariable = panelTag.getString("myVariable");
  super.read(nbt, provider, clientPacket);
}

//Same code but with easyWrite, see how easier it is? Please avoid using read unless necessary, and always call super in case
public void easyRead(CompoundTag nbt, HolderLookup.Provider provider, boolean clientPacket) {
  myVariable = nbt.getString("myVariable");
}
```

## createMenu (Optional)
Returns the menu that should be opened on right click

## displayScreen (Optional)
Returns the screen that should be displayed on right click if the menu is null

And, that's pretty much it. The rest is only based on your logic. You can see the methods `notifyRedstoneOutputs` and `checkForRedstoneInput` which are frequently used by all the other panels the mod provides by default. The rest is up to you, have fun!

Crafted with <3 by LiukRast
