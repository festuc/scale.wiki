# Welcome to my scale
## Introduction
This are a point of sale made for our shops at www.tulsa.eu.
This is designed to be multi-point of sale working together. 
One of point of sale contain a web service and a minimal desktop for run Firefox in kiosk mode. 
The others points of sale just contain a minimal desktop running Firefox in kiosk mode to. 
In a large installation a server without scale, even without graphics enviroment can be used

## Hardware Components
### At least one computer. 
I do it with a raspberry pi4 in a structure for commercial scale and all components see photos. I install a archlinux 64 with standard nginx php and mariadb services and zsh, lxqt, firefox and inkscape latex for user-space 

### A commercial scale. 
It's a point of sale intended to work with a scale named DIBAL DPOS 400.
This Dibal's scale is USB controlled with a bash script that put product price in dibal display and save weight to a mariadb memory table.
If you don't have a scale, this program will work with some limitations in a bulk products. You need to put weight manually in each relation line (it's logic)

### A multi-touch little display
I get this screen https://www.amazon.es/gp/product/B07PKLGMSY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1 due this little size is required for get more work space in my shops

### A numeric keyboard. 
Some USB numeric keyboard requires plug to archlinux every time i restart computer.  Targus AKP10EU requires unplug and plug every boot, so i don't use it. I use a 9€ keyboard https://www.amazon.es/gp/product/B01JGFX45M/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1 that not require plug every time and num lock is selected by default. 

### A 2d Scanner 
I have some EAN products on my shop, and some of my commands can be recorded in a qr matrix, because I have not a full keyboard. 
This is a very fast response scanner and works well with archlinux 
https://www.amazon.es/gp/product/B0819BWB9Y/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1

### A Escpos printer. 
I need to do receipt for every sale, so the fast way is a ticket printer. 
I have a old CT-2000 from CITIZEN that work flawesly with https://github.com/mike42/escpos-php I send gratitude to mike for their amazing job. In tiquet.php you can be some hacks for get € sing and others thing what i do with their software.

### A DYMO's labelwriter 450 for stickers.
In my shop i sell almost products in a bulk, so i need to print a sticker with price for costumers can see their cost for kilo. 
I make this stickers on live with a script who make a [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) file and inskcape that form a [ps](https://en.wikipedia.org/wiki/PostScript) file to sent to printer.
Unfortunately DYMO is not detected with rpi cups. I guess it have not a drivers for arm computers. So for work i share printer across internet to one x86_64 computer who thanks to [USB/IP](https://wiki.archlinux.org/index.php/USB/IP) control remotely this printer.

### A cashkeeper machine for get the cash
We can use a https://www.cashkeeper.es/ck-series/ for get cash in a safe place. It require a windows computer to control him. 
But this windows can connected across a socket from our web page for ask for a cash requires. 

### A verifone P400 
It's a TODO work. Verifone P400 is a credit/debit card reader for USB. Unfortunately I can not get good documentation for work in it. 
