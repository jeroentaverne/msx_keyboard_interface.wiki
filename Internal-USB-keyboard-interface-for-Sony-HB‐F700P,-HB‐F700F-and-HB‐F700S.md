👋 Hi, I’m Jeroen Taverne.

I have created an internal USB keyboard interface for Sony HB-F700P, HB-F700F and HB-F700S

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/test_setup.jpg"/>

# This page gives instructions how to mount the internal interface.

## Notes before disassembly

- Remove all cables
- Remember the position and length of the removed screws
- Put leftover parts in a plastic bag inside the case, so the machine can be made original again if needed
- The currently unused connections on the interface are for future use (Z80 running at 7 MHz or faster, speed switch by key combination, will require Z80 swap) 
- Make your MSX look nicer by cleaning the removed parts with a bit of water, soap and magic eraser

## Remove cover

- Remove 4 screws on the sides of the case
- Gently pull the cover to the back and pull it up

## Remove floppy drive

- Pull out the 4 pin power and 34 pin data cable
- Remove two screws of the floppy drive bracket
- Remove drive bracket including drive

## Remove internal keyboard cable

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/remove_cable.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/cable_removed.jpg" height="250"/>

## First quick test

- If you want to do a quick test without removing the front panel, jump to "Connect USB connector cable and optional reset cable to interface"

## Remove LED cable

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/led_cable.jpg" height="250"/>

## Remove front panel

- Remove the screws as seen on the pictures below
- Gently remove the front panel

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/screws1.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/screws2.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/bottom.jpg" height="250"/>

## Remove 2 cartridge trays

- Remove 4 black screws from the 2 cartridge trays
- Pull the plastic cartridge trays out

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/trays.jpg" height="250"/>

## Remove metal front bracket

- Remove the screws as seen on the pictures below:

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/screw1.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/screw2.jpg" height="250"/>

- Pull the metal of the sides out a bit, so the front bracket can be removed

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/frame_remove.jpg" height="250"/>

## Optional: Solder supplied reset wire

- This will make it possible to reset the MSX using CTRL+ALT+DEL
- Connect the reset wire to the wire on the mainboard as shown on the picture below

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/reset_wire.jpg" height="250"/>

## Remove DIN connector

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/remove_din.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/din_removed.jpg" height="250"/>

## Mount USB connector

- Mount the supplied USB connector using the supplied spacers and screws

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/usb.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/back_usb.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/front_usb.jpg" height="250"/>

## Reassembly 1

- Mount metal front bracket
- Mount cartridge slot trays

## Connect USB connector cable and optional reset cable to interface

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/connect_wires.jpg" height="250"/>

## Mount interface in 13 pin white connector

The interface has a 13 pin black connector which needs to be inserted into the 13 pin white connector. Make sure to insert it the correct way as shown of the photo.

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/cable_removed.jpg" height="250"/>

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/mount_interface.jpg" height="250"/>

## Testing!

- Connect USB keyboard and turn power on

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/complete.jpg" height="250"/>

## Reassembly 2

- Mount front panel
- Mount top cover

## Finished if no turbo is required

# Turbo addition

## Replace the Z80A by a faster Z80 (>= 8MHz)

## Modify VDP PCB

- Remove VDP PCB
- Replace wire by two pins as shown on the photo
- Solder 6 pins header on the bottom of CN303
- Connect wires to the new pins as shown on the photo

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/vdp_clock_pins.jpg" height="250"/>
<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/vdp_wires.jpg" height="250"/>

## Connect extra wires to the keyboard interface

- Reset wire is not optional and required when turbo is used!

<img alt="" src="https://github.com/jeroentaverne/msx_keyboard_interface/blob/main/photos/turbo_wires.jpg" height="250"/>

Use CTRL+ALT+SCROLL LOCK to toggle turbo
