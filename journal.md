# Ghost

# Project journal

# 8th December: Journal 1 - The beginning

I have made different kind of keyboard till now.

I have made Alice style keyboard, basic keyboards, keyboards with backlit. 

But, I have always struggled in making with display. 

So, this time I tried to make it with display. 

Putting the display on the PCB looks wired so I wanted to put it on the keyboard case. 

So, it was a bit hard and new. 

---

# 8th December: Journal 2 - 

I started my building from the schematic. 

I used xiao rp2040 at first. 

Placed my switches as my plan. 

Wired them in row and columns with 1N4148 diodes. 

I faced one problem that Xiao rp2040 does not have enough pins to connect my Switches. 

So, I moved to raspberry pi pico. 

I needed a proper layout. So, I made a layout using Keyboard layout editor

![alt text](images/image.png)

Placed all the switches as my layout from KLE

![alt text](images/image-1.png)

Made a Diagram with raspberry pi pico diagram for easy visual. 

Made a table of Rows and Columns. 

![alt text](images/image-2.png)

Made some boxes and added text labels on them to make it easily understandable. 

Assigned footprint on all of them.

I used SMD ribon display.

### Footprints
- Switches: Used Cherry MX for the switches
- Diodes: Used 1N4148W SMD footprint 
- Display: Used ST7735 SMD ribon footprint

**Schematic was done for now**

# 8th December: Journal 3 - The PCB

Updated all the parts from schematic to the PCB editor.

Arranged all the switches in the PCB with the help of keyboard.json from KLE. 

Placed the diodes with their connected switches. 

Wired all of them together the way they should be connected with each other. 

Placed the Pico on the right side of the switches. 

![alt text](images/image-3.png)

Placed the display footprint under the Pico. 

Connected them with the pico and there passive parts. 

Poured copper GND layer on both front and bottom layer. 

![alt text](images/image-4.png)


# 9th December: Journal 4 - 

The right side of the pico was eampty and looking wired. So, I decided to add something there. 

I added a rotery encoder there. 

On the schematic I added a EC11J0924411 symbol and assigned its footprints. 

![alt text](images/image-5.png)

Placed it in the PCB editor and wired it with the Pico. 

![alt text](images/image-6.png)

Added 3d model on all these parts to export it as step file. 

# 9th December: Journal 5 - 

As the PCB was done so it was time for the CAD. 

I started from the switch layer. 

I got a DXF sketch for my top cover from [swillkb](http://builder.swillkb.com/)

![alt text](images/image-7.png)

Used the PCB step file I got from KiCAD as reference. 

Made the 3d model of the Top cover with cutout for switches, encoder and the a cut to slide in the Display ribon through the hole. 

Placed the display model on the display cutout, removed the ribon from the 3d model as it will go inside to the enclosure the the pcb. 

Drafted the Bottom case too. 

![alt text](images/image-13.png)

I was following the sandwitch mount method. 

# 9th December: Journal 6 - 

I made a top layer to holde the switch layer attached with the bottom case.

But I made an issue. The issue was I made same cutouts like the switch layer. 

When I went to place keycaps, I realised this problem cause there was no gap tor keycap when its clicked. 

![alt text](images/image-15.png)


So I had edit this top cover. 

After editing, I placed keycaps on all of these switches. 

Made some cutouts for easy usage. 

added 4 screw holes on the 4 corners of the bottom layer and the top layer. 

Fixed them and added some colors on the bodies. 

![alt text](images/image-14.png)

# 9th December: Journal 7 - 

As the CAD was done too so I moved to the firmware part. 

I made the firmware using QMK msys. 

Wrote my config in my keyboard.json file in the QMK folder. 

Wrote keymaps in the keymap.c file 

![alt text](images/image-8.png)

At the end of it the firmware was done. 

Finally, The keyboard is done. 

# 9th December: Journal 8 -

The keyboard was done!!

I thought but it was not. 

During exporting the CAD models, I realised one thing that nothing holds the display attached. 

So I tried some other ways to hold it with the case. 

But it is too hard to fit it in. 

So I decided to move to the I2C display module. 

I planned to fit the display on top of the case and connect it to the PCB with wires.

So, I used a 4pin female connector on the PCB.

Modified the Top layer and the switch layer as I wanted. 

![alt text](images/image-9.png)

Still here was a problem, The space between the switch layer and the PCB was so tight that a connector will not fit here. 

So I removed 4 pin connector from the PCB and used 4 1x1 connector and assigned testpoint footprint. 

![alt text](images/image-10.png)

![alt text](images/image-11.png)

Now it does not require a wide space and bare wired can be soldered on it. 

Updated these in the Cad. 

Modified CAD Models based on these references. 

Used M2 screws and 1.65mm diameter hole to attach the display on the Top layer. 

Now this was really over. 

![alt text](images/image-12.png)