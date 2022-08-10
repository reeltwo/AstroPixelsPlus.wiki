# AstroPixelsPlus Firmware

AstroPixelsPlus is an alternative firmware implementation for the [AstroPixels](https://shop.we-make-things.co.uk/index.php?route=product/product&product_id=56) PCBs.

# Defining JawaLite actions

You define new JavaLite (Marcduino) actions by creating blocks such as this one:

```C++
MARCDUINO_ACTION(FrontHoloOn, *ON01, ({
    // Front Holo Dim cycle random color
    ... action body ...
}))
```

* ** FrontHoloOn ** function name
* ** *ON01 ** JawaLite/Marcduino action string (or prefix)

