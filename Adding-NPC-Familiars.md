# Adding NPC Familiar support to MSFM in EET

Most of the action takes place in the file here: ```msfm/lib/familiars_npcs.tph```

Added ```ACTION_IF GAME_IS ~eet~ THEN BEGIN``` section to the bottom of the file. This file controls the how and what scripts and data that MSFM copies into the game, and this section is what is active if the game type is determined by the installer to be EET.

The process of adding support is different based on which expansion the NPC shows up in.

# BG2 or ToB

For an NPC that is present in BG2 or ToB, the only file that needs to be modified is ```familiars_npcs.tph```.  All you have to do is go up to the BG2 section and copy into the EET section the relevant lines that refer to that npc's existing BG2 support.

Example ```familiars_npcs.tph``` using Edwin (BG2 and ToB lines only):
```
// EET keeps BG2 references as is
COPY ~msfm/content/bg2_familnpcs/rgfnedw.itm~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736
  SAY UNIDENTIFIED_DESC @822
  SAY DESC @822
  
COPY ~msfm/content/bg2_familnpcs/rgfnedw1.itm~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736
  SAY UNIDENTIFIED_DESC @823
  SAY DESC @823

// EET keeps BG2 references as is
COPY ~msfm/content/bg2_familnpcs/rgfnedw.cre~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736

COPY ~msfm/content/bg2_familnpcs/rgfnedw1.cre~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736

// EET BG2 dialog should work as is
COMPILE ~msfm/dialog/bg2_famnpc~

// BG2: rgfnedw.baf, ToB: rgfnedw1.baf
COMPILE ~msfm/bcs/bg2_famnpcs/rgfnedw.baf~
COMPILE ~msfm/bcs/bg2_famnpcs/rgfnedw1.baf~

COPY_EXISTING ~edwin.bcs~ ~override~
EXTEND_BOTTOM ~edwin.bcs~ ~msfm/bcs/bg2_famnpcs/rgfnedwx.baf~

COPY_EXISTING ~edwi25.bcs~ ~override~
EXTEND_BOTTOM ~edwi25.bcs~ ~msfm/bcs/bg2_famnpcs/rgfnedwy.baf~
```

# BG1

NPCs present in BG1 will have to have their files copied over from the relevant BG1 folders and into the new eet familiar folders, and those files will have to be edited to use the EET reference mapping as per the modder readme in the EET install directory. For text files, this is fairly straightforward, but for the ```itm``` and ```cre``` files you will have to edit them in near infinity and there are a fair number of changes needed.

Example ```familiars_npcs.tph``` using Edwin (BG1 lines only):
```
// Need a modified item for EET BG1 (Ensure item file reference the conventions used below)
COPY ~msfm/content/eet_familnpcs/rgfnedw2.itm~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736
  SAY UNIDENTIFIED_DESC @838
  SAY DESC @838

// Need a modified creature for EET BG1 (Ensure creature files reference the conventions used below)
COPY ~msfm/content/eet_familnpcs/rgfnedw2.cre~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736

// Need to add modified dialog for EET BG1 refs
COMPILE ~msfm/dialog/eet_famnpc~

// BG1: rgfnedw2.baf
COMPILE ~msfm/bcs/eet_famnpcs/rgfnedw2.baf~

// EET uses a differently named "edwin_.bcs" file for EET BG1 Edwin that it has already copied to override
EXTEND_BOTTOM ~edwin_.bcs~ ~msfm/bcs/eet_famnpcs/rgfnedww.baf~
```
Example ```msfm/content/eet_familnpcs/rgfnedw2.itm``` using Edwin
```
TODO
```
Example ```msfm/content/eet_familnpcs/rgfnedw2.cre``` using Edwin
```
TODO
```
Example ```msfm/bcs/eet_famnpcs/rgfnedw2.baf``` using Edwin
```
This file is literally unchanged from "msfm/bcs/eet_famnpcs/rgfnedw.baf"
Should test just copying the BG1 version directly, or if doing so would conflict with BG2 version
```
Example ```msfm/bcs/eet_famnpcs/rgfnedw2.baf``` using Edwin
```
This file is almost unchanged from "msfm/bcs/eet_famnpcs/rgfnedwx.baf", but with the references updated to point to rgfnedw2 instead
If copying the BG1 file as is works, could just copy the source file for this as well
```

Example ```msfm/dialog/eet_famnpc/rgfnedw2.d``` using Edwin
```
BEGIN ~RGFNEDW2~
	

	IF ~!Name("Edwin",LastTalkedToBy)~ THEN
	BEGIN RG00
		SAY @706

		IF ~~ THEN
			DO ~MoveToObject("Edwin")~
			EXIT
	END


	CHAIN
	IF ~Name("Edwin",LastTalkedToBy)~ THEN RGFNEDW2 RG01
	@707
	DO ~~
		== EDWINJ_
		@708
		== RGFNEDW2
		@709
	DO ~GivePartyAllEquipment() GiveItemCreate("RGFNEDW2",LastTalkedToBy,0,0,0) DestroySelf()~
	EXIT
```
The important difference in this file is the updated EET reference of the joinable Edwin NPC for BG1 ```EDWINJ_```, and the references to ```RGFNEDW2``` if we end up needing to keep it.

# SoD only

NPCs present in SoD only will have to have their files created from scratch.  Most likely it will be best to start from an existing NPC as a base, but, there will have to be some creative freedom excercised in choosing and naming new NPC familiars and setting up dialog for them.  That may go beyond the scope of this compatibility branch.

# BG1 and SoD NPCs

It's easy enough to just copy over the BG1 files and update the references to the new SoD references.  SoD has a defined XP cap of 500,000 so it should be possible to just use the 500,000 xp version of the BG2 familiar's stats and skill scripting in the SoD files, although that is something I currently have not tried yet.

Example ```familiars_npcs.tph``` using Edwin (SoD lines only):

```
// Need a modified item for EET SoD (Ensure item files reference the conventions used below) (keep stats same as bg1?)
COPY ~msfm/content/eet_familnpcs/rgfnedw3.itm~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736
  SAY UNIDENTIFIED_DESC @838
  SAY DESC @838

// Need a modified creature for EET SoD (Ensure creature files reference the conventions used below) (keep stats same as bg1?)
COPY ~msfm/content/eet_familnpcs/rgfnedw3.cre~ ~override~
  SAY NAME1 @736
  SAY NAME2 @736

// Need to add modified dialog for EET BG1 and SoD refs
COMPILE ~msfm/dialog/eet_famnpc~

// SoD: rgfnedw3.baf
COMPILE ~msfm/bcs/eet_famnpcs/rgfnedw3.baf~

// EET uses a differently named "bdedwin.bcs" file for EET SoD Edwin that it has already copied to override
EXTEND_BOTTOM ~bdedwin.bcs~ ~msfm/bcs/eet_famnpcs/rgfnedwz.baf~
```
The files mentioned here are essentially the same as the files mentioned in the BG1 section above, but pointing to the SoD specific references.

# Other Multi-Expansion NPCs

Work required is just the combination of whichever of the above criteria the NPC matches.

