Something that's always bugged me about a lot of dev boards is that they all want to boot in a completely different way even when using the same version of u-boot.  Initially I wasn't a fan of the small SPI boot rom that the Sabre-Lite and Marsboard use, but it actually turns out to be very useful as it keeps everything in one place.  Much like the BIOS on a PC, you can use it to configure things like boot order. It also removes the need to put u-boot on every sd-card, usb stick, sata drive...

The setup on the Riotboard is a bit of a pain. There's no SPI boot rom, and the u-boot environment is stored in the eMMC even when you're booting from an SD card.  That last part has always been problematic as it means a SDcard that works in one board may not work in another if there's a conflicting u-boot environment saved on the eMMC - u-boot itself gets loaded from the card and any environment from the eMMC.

Page 20 of the riotboard schematics shows a not-installed SPI flash device just waiting to be used...

[[/images/2-before.jpg]]

Of course, it's not so simple. By default it's jumpered to the as-yet-unused Cortex-M for the OpenSDA, so there's four tiny 0402 resistors to move, two on the bottom - R295 & R296 moved to R302 & R303

[[/images/2-after.jpg]]

and another two on the top:

[[/images/3-after.jpg]]

R298 to R304 and R297 to R305. Yep, crap soldering, if you can do better on 0402's with lead free solder then I have a favour to ask :D

With that done, I added this to the dts

```
&ecspi1 {
        fsl,spi-num-chipselects = <1>;
        cs-gpios = <&gpio5 17 0>;
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_ecspi1>;
        status = "okay";

        flash: m25p80@0 {
                compatible = "amic,a25l016", "jedec,spi-nor";
                spi-max-frequency = <20000000>;
                reg = <0>;
        };
 
};
```
then added the jedec id for the rom I'm using to spi-nor.c and I can see the device in Linux and program it.

But.....  (yes, there's always a 'but')..

This is where the problems begin.  There's no way to configure the board to use it with the boot switches, our choices basically amount to picking which SD card or the usb manufacturing mode style download.

Buried in the depths of the 5700 page reference manual is this useful table:

[[/images/8-8.jpg]]

So what's needed is for BOOT_CFG1[4] to be 1 and we can get access to Serial ROM for a boot device.
BOOT_CFG1[5:6] are available on the boot switches but 4 is tied low. To solve this, we have to remove R246 and install a zero ohm at R322.

Then we have:

[[/images/8-20.jpg]]

Fortunately most of these defaulting to 0 is fine.    But....

This is a problem:

[[/images/8-23.jpg]]

U22 is on ECSPI-1, but for reasons unknown it's CS is on DISP0_DAT23 instead of EIM_EB2.
This is odd, the Embest folks managed to get the right CS pin on the Marsboard.

fortunately not all is lost, EIM_EB2 is available at R285 as it's pulled low for BOOT_CFG4[6] meaning it should be posible to remove R304 and do a wire-add from R285 to pin1 on U22.

[[/images/1a.jpg]]

If you need to ask how I found out which of these un-labeled resistors are which, you probably don't want to know :)

Wire-add first:

[[/images/wadd.jpg]]

Remember to remove R304,  don't do what I did first time and remove R305 because the R304 label on the silk screen is closer to R305.. It doesn't work very well if you do it that way!

[[/images/r304.jpg]]

then a couple of mods to the dts to use the new CS0

<pre>
&ecspi1 {
        fsl,spi-num-chipselects = &lt;1&gt;;
        cs-gpios = &lt;&gpio<b>2 30</b> 0&gt;;
        pinctrl-names = "default";
        pinctrl-0 = &lt;&pinctrl_ecspi1&gt;;
        status = "okay";

        flash: m25p80@0 {
                compatible = "amic,a25l016", "jedec,spi-nor";
                spi-max-frequency = &lt;20000000&gt;;
                reg = &lt;0&gt;;
        };
};
</pre>

and we need to make sure it's muxed properly

<pre>
                pinctrl_ecspi1: ecspi1grp {
                        fsl,pins = &lt;
                                MX6QDL_PAD_EIM_D16__ECSPI1_SCLK         0x100b1
                                MX6QDL_PAD_EIM_D17__ECSPI1_MISO         0x100b1
                                MX6QDL_PAD_EIM_D18__ECSPI1_MOSI         0x100b1
                                <b>MX6QDL_PAD_EIM_EB2__GPIO2_IO30      0x000b1</b>         /* CS0 */
/*                                MX6QDL_PAD_DISP0_DAT23__GPIO5_IO17      0x000b1        */
                        &gt;;
                };
</pre>
Now boot and check we can see the flash device with the new connection:
```
[    0.187806] m25p80 spi0.0: a25l016 (2048 Kbytes)
[    0.188494] spi_imx 2008000.ecspi: probed
```

Lastly, move R246 to R322

[[/images/4.jpg]]

at this point the boot switches gain an additional option

### SPI

Switch|D1|D2|D3|D4|D5|D6|D7|D8
---|---|---|---|---|---|---|---|---
SW1|On|Off|Off|On|
<br>
