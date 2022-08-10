# AstroPixelsPlus Firmware

AstroPixelsPlus is an alternative firmware implementation for the [AstroPixels](https://shop.we-make-things.co.uk/index.php?route=product/product&product_id=56) PCBs.

## Defining JawaLite actions

You define new JavaLite (Marcduino) actions by creating blocks such as this one:

```C++
MARCDUINO_ACTION(FrontHoloOn, *ON01, ({
    // Front Holo Dim cycle random color
    ... action body ...
}))
```

* `FrontHoloOn` function name
* `*ON01` JawaLite/Marcduino action string (or prefix)

The Marcduino command handler will automatically find your action block based on the received Marcduino command string. It will do a partial match if the defined action string is shorter than the received action string. So for example if you define the Marcduino action `*ON` any thing starting with `*ON` will match that action block. The code in the action block can call `Marcduino::getCommand()` to receive the remainder of the received action string. `getCommand()` will return the string starting after the matched portion.

## Processing JawaLite commands

To process a received Marcduino/JawaLite command 

```C++
// Close panel number one (handle by the actions in this unit)
Marcduino::processCommand(player, "*CL01");
```

## Sending JawaLite commands to other devices

To send Marcduino/JawaLite action to another part of your droid call:

```C++
// Send open panel number one to another part of the droid
Marcduino::send("*OP01");
```

