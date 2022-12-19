The PCB can be ordered with the gerbers files found [here](https://github.com/sd2psx/pcb/releases/tag/rev1). It is recommended to order fully populated PCBs, as some components are very fine pitched.

# PCBs

If you want to order your PCBs from [JLCPCB](https://jlcpcb.com):

1. Click on "Instant Quote"
2. Uploader "gerbers.zip
   
![Order Screen 1](images/JLC_1.png)

3. Select PCB Thickness: 0.8mm
4. Select Surface Finish: ENIG
5. Select "Gold Fingers"
6. Activate switch at "PCB Assembly"

![Order Screen 2](images/JLC_2.png)

7. Click "Assemble on Top" (should be default)
8. Click "Confirm" at PCB Assembly

![Order Screen 3](images/JLC_3.png)

9.  Click "OK" at the PCB Size requirement
10.  Click "Next" on the right side
    
![Order Screen 4](images/JLC_4.png)

11. Upload bom.csv
12. Upload pos.csv
13. Select "Others/Others" at purpose - Add Description "Prototype"
14. Next
15. Check if all parts are available - press next
16. Press "Save to cart"

# Ordering 3D printed cases

If you also want to order some 3D printed cases for your PCBs, you can also do this it [JLCPCB](https://jlcpcb.com)

1. On the Instant Quote Screen select "3D printing"
2. Upload the Step files from [here](https://github.com/sd2psx/case/tree/main/rev3)
3. Choose your technology. SLA and MJF have proven to be working with the case. Other technologies may as well, but are untested.
4. Choose the material. If using Resin, "LEDO 6060 Resin" had good results. If using Nylon, PA12-HP has good results as well.
5. Add a product description

# OLED Screens

The OLED screens of the sd2psx units are not pre asembled, as they are through hole components you have to order separately.

By the time of writing, this [AliExpress offer](https://de.aliexpress.com/item/32638662748.html?spm=a2g0o.order_list.order_list_main.5.717b5c5fEMXcaV&gatewayAdapt=glo2deu) was still active. 
Make sure to order the "New" version in this offer, as the other OLEDs may either not fit the case or use different connection types.

![OLED](images/OLED_reference.png)

# Self-Print a Case

[john3d](https://www.printables.com/model/315588-sd2psx-case) created a case that is easily printable with FDM printers.