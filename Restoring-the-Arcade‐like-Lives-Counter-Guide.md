Hello! In this guide, I'll be walking you through how to restore the arcade-like lives counter that goes unused in the Sonic 1 Prototype.

To start off, in `main.asm` at the root of the repository, you're gonna need to enable the window plane's vertical position, otherwise you won't be able to see it normally in-game.

At `GM_Level`, you're gonna want to add in the following line:

`move.w	#$9200+%10011001,(a6)`

Anywhere between the VDP control port and the clearing of level variables. This is what enables the window plane on-screen. (Note: The window plane overwrites the foreground plane.)

Next, executing the code. In `GM_LevelLoop`, you'll want to add in the following branch:

`bsr.w	Lives_Window_Plane`

The reason as to why we are putting it in the level loop is so that it automatically updates when you lose or earn a life, rather than updating every time the level resets.

Now that we have those out of the way, it's time to adjust the VRAM locations. You're gonna want to go to `leftovers\routines\Lives Window Plane.asm` for this part.

The following lines will need adjustments:

`move.l	#make_art_tile(ArtTile_Early_Lives_Icon,0,1)<<16|make_art_tile(ArtTile_Early_Lives_Icon+1,0,1),d2`

`move.l	#make_art_tile(ArtTile_Early_Lives_Icon+2,0,1)<<16|make_art_tile(ArtTile_Early_Lives_Icon+3,0,1),d2`

Now the way that the early lives icons are displayed are unlike the final and what's currently used in this prototype, but for simplicity sake we are going to make these use the same VRAM location as what's already loaded into VRAM.

Replace those lines with the following lines:

`move.l	#make_art_tile(ArtTile_Lives_Counter,0,1)<<16|make_art_tile(ArtTile_Lives_Counter+2,0,1),d2`

`move.l	#make_art_tile(ArtTile_Lives_Counter+1,0,1)<<16|make_art_tile(ArtTile_Lives_Counter+3,0,1),d2`

Now that lives properly display, we still have one last thing left to do, there's still quite a bit of mess on the window plane. This is because the invincibility stars that are loaded into VRAM affect the window plane, so we'll need to stop them from loading in VRAM.

Go to `_include\Pattern Load Cues.asm`, and find the following line:

`plcm    Nem_Stars,    ArtTile_Invincibility ; invincibility stars`

Comment out or delete this line, now the window plane should look less like a mess. That concludes this guide, hope it helps!