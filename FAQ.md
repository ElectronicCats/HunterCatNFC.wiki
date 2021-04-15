In this section, you will find the most frequently asked questions and some solutions regarding the use of the Hunter Cat NFC.

Can I exchange the cap on my Hunter Cat NFC?

Of course, you do! You must use an Allen key to remove the M2 screws. Once done, uncover the plate and turn the lid. Put it back in place and screw it back in.

Does the Hunter Cat NFC have all the modes that are explained here available out of the box?

The Hunter Cat NFC will have firmware preloaded by default on the detection of NFC readers. To use the other available modes, the user must upload the firmware “HunterCatNFC_AllOne.ino” available in the Hunter Cat NFC “Firmware” folder to the board.

Did I upload new firmware to my Hunter Cat NFC and only one solid red LED is flashing?

There can be two possible problems:

1.- The firmware had problems when being uploaded to the board:

In some cases, when uploading the firmware to the board, there may be a problem, either disconnection or an error in the port. So it generates an error in the Hunter Cat NF and turns on that LED.

To solve it, just try to upload the firmware to the board again, making sure it is done correctly.

2.- The firmware has a syntax error or something wrongly programmed

If the firmware presents a syntax error or erroneous elements, Arduino IDE will mark where said error is found. The user must correct it and upload it back to the plate, thus solving the problem.

In either case, solving the problem, the flashing of the red LED will stop and the Hunter Cat NFC will work normally.

Why can't my Hunter Cat NFC detect the NFC reader?

To solve this problem, check each one in order.

1.- Check if the NFC reader is turned on or connected to the power.

2.- Bring the Hunter Cat NFC antenna closer to the area indicated on the reader without damaging or pressing against the reader.

3.- Press the RESET button to reset the card and bring the Hunter Cat NFC back to the reader.

Can I only program my Hunter Cat NFC with Arduino?

At the moment, yes, but we are working to bring the experience soon to CircuitPython

Why can't I upload my firmware to the board if the syntax is correct?

First, you must make sure that all the necessary add-ons (libraries, extensions previously described in this manual) are installed correctly.

If the problem persists, you should check on which COM port your Hunter Cat NFC was numbered on your PC: look on your PC for "Device Manager" → "Ports (COM and LPT) there should be listed all connected and numbered devices.



Once you have it well located, in the Arduino IDE you will have to select the corresponding port to upload it.

Can I communicate the Hunter Cat NFC with my cell phone?

Yes, it can communicate as long as the cell phone supports NFC communication. It can be used with any device that has NFC technology.
