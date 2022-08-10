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

## Sending CommandEvents

`CommandEvents` can be sent by calling `CommandEvent::process()`. Multiple commands can be sent by separating the commands using carriage return or line feed. For example:

```C++
CommandEvent::process(F( 
   "LE000000|0\n"     /* Set all LogicEngine devices to Normal */
   "FSOFF\n"          /* Fire stripe off */
   "BMOFF\n"          /* Bad motivator off */
));
```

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

## Defining multi-step cancelable animations

```C++
MARCDUINO_ANIMATION(ShortSequence, :SE06)
{
    DO_START()
    // Logic engine alarm
    DO_COMMAND("LE105000")
    // Play scream-3 and wait 500ms
    DO_MARCDUINO_AND_WAIT("$623", 500);
    // Logic engine failure
    DO_COMMAND(
        // Logic engine failure (all)
        "LE20000\n"
        // Holo Short Circuit
        "HPA007|7\n"
        // Fire strip spark for 1000ms
        "FS11000\n"
        // Charge Bay Indicator flicker for 6s
        "CB20006\n"
        // Data Panel flicker for 6s
        "DP20006\n"
        // Smoke on
        "BMON\n")
    // Wait 3 seconds
    DO_WAIT_SEC(3)
    DO_COMMAND(
        // Smoke off
        "BMOFF\n"
        // Fire strip off
        "FSOFF\n")
    // Wait 3 seconds
    DO_WAIT_SEC(3)   
    DO_COMMAND(
        // Charge Bay Indicator disabled for 8s
        "CB10008\n"
        // Data Panel disabled for 8s
        "DP10008\n"
        // Holo off
        "HPA000|0\n")
    // Slowly open/close all panels using limited pulse range
    DO_SEQUENCE_VARSPEED(SeqPanelAllOpenCloseLong, ALL_DOME_PANELS_MASK, 700, 900);
    // Fake being dead for 8 seconds
    DO_WAIT_SEC(8)
    // Ok We are back!
    DO_RESET({
        // Call out to external function to send reset commands to the various devices
        resetSequence();
    })
    DO_END()
}
```