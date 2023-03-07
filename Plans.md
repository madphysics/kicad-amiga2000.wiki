kicad-amiga2000 -- Forked from [https://github.com/rhaamo/kicad-amiga2000](https://github.com/rhaamo/kicad-amiga2000)

This is mostly a bit of fiddling to get back into kicad and also consider some Amiga 2000 related messing about.

Some ideas that have been knocking about in my head over the state of my own A2000 and maybe trying an update to make sure it still works into the future and to see what interesting things can be done.

Ideas knocking about in my head

* 4 layer board, mostly SMT chips.
    * Use capacitor arrays, SMT arrays for resistors rather then though hole.
    * EMI SMT "T" components (murata make them I think)
    * Move to HCT logic family for discrete bits. I think that is compatible.


* Change the chipram from 8x (256k x 4) (1 Megabyte) to support the chance to use a 2MB Agnus directly, with jumpers to chose 512/1024/2048 versions.
    * Move to SRAM based, so need 16Mbit total, as either 1Mx16 or 2* 1Mx8 (In parallel) can get 5V acceptable chips
        * IS62C10248al, AS6C8008-55ZIN or CY62167ELL-45ZXI -- Potentially put footprints in for both so Either option can be used. Needs to be checked.
    * Interface from Agnus needs to be changed to handle CAS/RAS being converted into full address range and then using CAS/RAS to generte the CE and OE/WE flags as well. Can do with discrete logic.
        * Looks like RAS1 becomes an address line with 2Meg Agnus, and so only 1 RAS/bank then. So to swap between the 2 modes would need to handle using the fact on a 512/1Meg system you have 2 banks and so use either RAS as the trigger, and then use RAS1 as an address indicator.
    
    * XCLK issues with the 2Meg chip, needs some kind of external XCLK mux circuit, on A3000 it is inside Gary etc. See [https://www.vcfed.org/forum/forum/genres/commodore/77272-amiga-2000-2mb-chip-ram-upgrade-and-genlock-timing](https://www.vcfed.org/forum/forum/genres/commodore/77272-amiga-2000-2mb-chip-ram-upgrade-and-genlock-timing) But looks like need to use the XCLKEN to swap between the XCLK from Video ports and the 28MHz Oscillator, and then feed that output into Agnus on it's 28Mhz Clock. Can you do this with the old Agnus? (Checking A600, it does this.. it also does some bonkers stuff with the XCLKEN as well, not sure why.)


* Support for 16 or 28Mhz 68000 as a cheap nasty hack, not really more than just a bit of playing.
    * if using the 68HC000 to go above it would need some local clock changes and some logic to sort out the EClk for CIA access,
    * If changing things, maybe a cpld to remove the Data bus buffers and it can then include this logic etc. Then jumpers to select clock 2x, 4x mode etc.

* Replace clock chip with the Epson version, no ext oscillator. Also fix/remove battery charge circuit, so it's a simple coin cell.

* CIAs replaced with a CPLD
    * Saves having to source CIAs and can change the protection on the I/O to stop them dying when hot plugging etc

* Gary & Ramsey replaced with CPLD/FPGA?
    * Is an idea, could maybe help having to source them and by doing that could help with the Chipram update and possibly some other bits as well.
    * CIAs into same FPGA?1?

* Replace video hybrid with [https://github.com/SukkoPera/OpenAmigaVideoHybrid](https://github.com/SukkoPera/OpenAmigaVideoHybrid)
    * Either as a socketed or directly on the motherboard option.

* Power supply change to allow ATX directly
    * Use ATX 20/24 pin connector.
    * Need to generate the -5 directly from 12V
    * Consider just using +/-12V and generating +/-5v directly?
    * Or even just using 12V and generate everything on board, see what is needed to generate at the power levels needed. Then can use basic AC->12V.
    * Tick signal replacement? Switchable 50/60Hz? Can use a counter style, with jumper to select 50 or 60 Hz

* Flashrom replacement for Kickstart?
    * Allow maybe 2 images, and allow selection between the two.
    * Potentially allow (with the gary and other changes) allow the non usedimage to be written to? Could be interesting.
    * Initial image programming? Maybe sockets for chips? (2x 8bit wide?)
    * Needs looking into, would like it use existing KS ROM maybe and have flash as a "switchable" update. Need to see if there are any parallel flash chips that can be programmed via SPI or such.

* Potentially a PS2 or USB to Amiga module, based off another project. Maybe as an add in module? Mount the KB connector or module etc. Potentially use this to "detect" power on key presses and maybe select kickstarts etc.

* Built in flicker fixer?
    * With header on board to allow a DB15 to be connected.
    * Needs to pass though > 15kHz modes.
    * See what options. Maybe do a header that takes the pi zero based one that exists. fit it in the someplace near the video slot

## Wilder Ideas
* Could add the 2620/2630 onto the board, or design it in as a 020/030 version of the A2000? So use SRAM for fastram etc, have to consider the bus logic.. Is an mad idea... 
* Potential for one of the 68k replacement projects onto the board? Pi based etc?
