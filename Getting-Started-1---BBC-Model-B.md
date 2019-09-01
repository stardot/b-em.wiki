# B-em getting started guide

Once b-em has been installed and loaded, it isn't obvious how to use it, particularly for those new to the BBC micro, or who have forgotten the commands required to make it work. Even for those who remember how to use it b-em emulates quite a lot of rare hardware, which requires a little effort to set up and get working. This guide is intended to walk the user through some of the features of the program using some demonstration media included with the program.

## BBC Model B

The BBC Micro computer originally came in two versions, Model B and a cut down version which is the Model A. It is significantly easier to use a Model B with a disc drive. Acorn provided a disc controller based on the 8271 controller, and so this has become the standard method of loading programs in emulators. It is the default configuration in b-em and the majority of disc and tape images will work in this configuration. From the `Model` menu, ensure that the `BBC B w8271 FDC` is selected.

The computer came with a disc containing programs which demonstrated the capabilities of the machine. This is included in the archive. To open it, use `Disc`->`Load Disc :0/2...` from the menu. Navigate to the path containing the b-em program. Change to the `discs` directory and select `Welcome.ssd`. This in effect inserts the disc into the drive. Its directory can be viewed using the command

`*.`

Note, b-em is configured so that the keys are in the same location as on the BBC micro - press `@` to get a `*` on a UK keyboard, or `"` on a US keyboard.

However, to run the programs, all you need to do is press SHIFT-Break. Break is the F12 key on the PC keyboard. This will run the configured programs which guide the user through the demonstration programs.

## Cassette tape

Most users started without a disc drive, so had to use a cassette tape to store programs. This was typically a cassette player used for recording or playing music. This has been emulated in b-em. To load a tape, use the `Tape`->`Load tape...` from the menu. As above, navigate to the b-em directory and go to the `tapes` subdirectory. Select `Welcome_B.uef` to load the tape version of the welcome disc. The computer needs to be put into tape mode, before loading the programs using:

```
*TAPE
CH.""
```

CH. is short for CHAIN, which loads the program into memory and runs it. The empty filename given tells the computer to load the first file on the cassette, which in this case is INTRO. The tape loads slowly, just as fast as it would on the original computer. It can be sped up by selecting fast from the `Tape`->`Tape Speed` menu. 
## BBC Master 128

The BBC Master 128 was a major upgrade to the BBC Micro. 