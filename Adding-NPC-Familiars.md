# Adding NPC Familiar support to MSFM in EET

## msfm/lib/familiars_npcs.tph

Added ```ACTION_IF GAME_IS ~eet~ THEN BEGIN``` section to the bottom of the file. This file controls the how and what scripts and data that MSFM copies into the game, and this section is what is active if the game type is determined by the installer to be EET.

The process of adding support is different based on which expansion the NPC shows up in.

# BG2 or ToB only

For an NPC that is only present in BG2 or ToB only, all you would have to do is go up to the BG2 section and copy into the EET section the relevant lines that refer to that npc's existing BG2 support.

# BG1 only

NPCs present in BG1 only will have to have their files copied over from the BG1 folder and into the new eet familiar folders, and those files will have to be edited to use the EET reference mapping as per the modder readme in the EET install directory. For text files, this is fairly straightforward, but for the itm and cre files you will have to edit them in near infinity and there are a fair number of changes needed.

# SoD only

NPCs present in SoD only will have to have their files created from scratch.  Most likely it will be best to start from an existing NPC as a base, but, there will have to be some creative freedom excercised in choosing and naming new NPC familiars and setting up dialog for them.  That may go beyond the scope of this compatibility branch.

# BG1 and SoD NPCs

It's easy enough to just copy over the BG1 files and update the references to the new SoD references.  SoD has a defined XP cap of 500,000 so it should be possible to just use the 500,000 xp version of the BG2 familiar's stats and skill scripting in the SoD files, although that is something I currently have not tried yet.

# Other Multi-Expansion NPCs

Work required is just the combination of whichever of the above criteria the NPC matches.

