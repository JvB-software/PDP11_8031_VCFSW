================================================================================
PDP-11 (RT-11SJ V05.03) CONSOLE IMITATOR FOR THE VCF-8031 KIT COMPUTER
================================================================================

OVERVIEW
--------
This firmware turns the VCF Southwest 8031 Kit Computer into a convincing
DEC PDP-11/23 console imitator running RT-11SJ V05.03 over the built-in serial
port. It is not a full PDP-11 instruction-set emulator; rather, it is a custom
8051 assembly ROM image that recreates the look, feel, and core Keyboard Monitor
(KMON) and Console ODT commands of a classic PDP-11 terminal session using the
stock 8031 hardware with zero circuit modifications.

CREDITS & HARDWARE ATTRIBUTION
------------------------------
All original hardware design, schematics, and PCB layout for the 8031 show
computer for VCF Southwest (VCFSW) are by Raymond Jett of ArcadeComponents
(with PCB layout translation by William Tucker). This software is solely a
third-party firmware addition written to imitate a PDP-11 console on that
original hardware.

  * Original Creator Website (Raymond Jett / ArcadeComponents):
    https://www.arcadecomponents.com/about.html

  * Original Hardware Repository (Schematics, Gerbers, BOM & Docs):
    https://github.com/channelmaniac/VCF_8031

  * Usagi Electric YouTube Build & Overview Videos:
    - Part 1 ("An 8-Bit Computer You Can Build in an Hour!"):
      https://www.youtube.com/watch?v=-2FYWUkpMhk
    - Part 2 ("Forth is an Insane Programming Language!"):
      https://www.youtube.com/watch?v=Yl-J5BXpVng

FEATURES & HARDWARE MAPPING
---------------------------
  * Serial Console (CN3): 9600 Baud, 8-N-1 (using the stock 11.0592 MHz crystal),
    automatic lowercase-to-uppercase conversion, VT100 screen clearing, and
    authentic DEC terminal character pacing.
  * Virtual System Disk RK0: (U6 62256 SRAM): Mapped to 0x2000-0x30FF (A15=0),
    supporting up to 8 files (512 bytes per block) and pre-seeded with
    README.TXT on boot.
  * Virtual Unibus Switch/Display Register 177570 (CN1 Port 1): Maps octal
    address 177570 directly to physical Port 1 (P1.0-P1.7) on the 20-pin I/O
    header for reading switches or driving LEDs.

SUPPORTED RT-11SJ COMMANDS
--------------------------
  DIR             - List files on virtual volume RK0:
  TYPE <FILE>     - Display the contents of a text file
  CREATE <FILE>   - Create a new file from terminal input (CTRL+Z to save)
  DEL <FILE>      - Delete a file from RK0:
  EXAMINE <OCT>   - Inspect octal memory address or 177570 (Port 1 switches)
  DEPOSIT <OCT>   - Latch an 8-bit octal value (000-377) onto 177570 (Port 1)
  ODT             - Enter Console Octal Debugging Technique (@ prompt; X=exit)
  HELP            - Display resident KMON command summary

BURNING THE EPROM (MINIPRO)
---------------------------
Program pdp11_8031_v4.hex (1,514 bytes, 0x0000-0x0616) onto a 2764 UV EPROM
(U4) using minipro:

  minipro -p "AT27C64" -w pdp11_8031_v4.hex -f ihex -s

(Substitute your exact 2764 chip part number as needed.)
================================================================================

This is an expedition into gemini ai.
The whole thing including documentation is vibecoded.
It turns out that it is a good way for me to still create something real from my imaginations and ideas, now that my brain is deteriorating. Gramps can't hold the program in his head like he used to. I found it very satisfying and rewarding, especially the struggle to convince the llm that this chip selection trick would really work. I had to make a simulation in Logisim Evolution to do that.

Have fun, and keep on programming! JC 26-12-2026

