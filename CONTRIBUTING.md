# Contributing

Gates of the Bosphorus is open to contributions that are in-scope and adhere to the mentality of minimizing impact to base game files (unless overlap is impossible) and retaining a "vanilla-like" feel. Ideally, GotB should seamlessly integrate with and complement the base game experience.

### Bug/Issue Reporting
If you find a bug or other problem with GotB, you can reach out via the following methods:
- Make an issue on GitHub (preferred)
- Ping me on the Official V3 discord, the V3 modding co-op, or the GotB discord.
- Comment on the Steam workshop page (I usually don't notice these)

### Pull Requests
Contributions should take the form of Pull Requests. PRs will be adjusted to comply with scripting conventions in GotB. Check any file to see how things are structured.

## Current Content Scope

The following countries/areas are in scope:
- GREFM: Greece (including Byzantium, the Ionian Islands, and Samos)
- BALKFM: Montenegro, Serbia, Bulgaria, Romania (and the Principalities), Bosnia, Albania
- TURKFM: Ottoman Empire (including Turkey)
- MGRBFM: Egypt, Tripolitania/Libya, Tunis, Fezzan
- HAYKFM: Kurdistan, Armenia

The following countries will eventually come into scope:
- BALKFM: Croatia, Slovenia
- LEVAFM: Syria, Lebanon, Palestine
- HAYKFM: Assyria

**Notes:
- Zionism, Pan-Arabism, & Iranian flavor are OUT OF SCOPE for this mod

## Mod Structure and Organization
This mod is broadly divided into the following "modules" which can be identified by their prefixes:  
grefm_: Contains content for Greece, Byzantium, and other Hellene, Rhomaios, and Urum countries  
balkfm_: Contains content for the Southern Slav, Romanian, and Albanian countries  
turkfm_: Contains content for the Ottoman Empire and the Turkish state  
mgrbfm_: Contains content for the Ottoman subjects in Northern Africa  
haykfm_: Contains content for the Kurdistan, Armenia, and Assyria states  
levafm_: Contains content for the Levantine countries  
eqfm_: Contains content for the Eastern Question and Expeditions; was formerly merged with turkfm  

These are other prefixing conventions used in this mod:  
*Generic and shared files are prefixed with "gbbf_"  
*Script imported from Community Mod Framework is prefixed with "com_" (this collides with Community Outfit Mod, but will not change)  
*Script imported from Morgenrote: Dawn of Flavor is prefixed with "mgr_" regardless of Morgenrote content pack origin  
*Script imported from This Land is Mine is prefixed with "tlim_" regardless of TLIM content pack origin  
*Script imported from "Awaken Thee Romanian" is prefixed with "atr_"  

There are leftover references to older modules that you might find:  
eocfm_: Once contained content for the Eastern Orthodox Church; has been superseded by Kingdom of God (kog_)  
byzfm_: Once contained content for Byzantium; has been merged with grefm_  
bulfm_: Once contained content for Bulgaria; expanded into balkfm_  

**Notes:
-The current mod acronym is GotB; my common prefix is "gbbf_"; this was set before the name from GBBF to GotB and will not change  
-The CMF trigger uses the much older "grefm_" generic acronym; this will not change  

## Naming Standards, Entry Prefixing, and Variable Names
- Entry names should be intuitive and readable, i.e. "grefm_bavarocracy_progress_var"  
  
The following entry prefix/suffix conventions should be following:  
 *Note: `module` should be replaced with according to which module the object belongs to, i.e. "grefm_bavarocracy_progressbar"*
- Alerts:  
- Amendments: amendment_gbbf_**
- Buildings: building_gbbf_**
- Characters: <module>_<TAG>_<last_name>_<first_name>
- Custom Loc: <module>_**_type
- Decisions: <module>_**_decision
- Decrees: decree_gbbf_**
- Diplo Actions: gbbf_**
- Diplo Plays: dp_gbbf_**
- Ideologies (Interest Group): ideology_gbbf_**
- Ideologies (Character): ideology_gbbf_**_leader
- Ideologies (Movement): ideology_gbbf_**_movement
- Journal Entries: je_<module>_**
- Journal Groups: je_group_gbbf_**
- Messages: <module>_**        <---- DO NOT prefix with "notification_"
- Political Movements: movement_gbbf_**
- Production Methods: pm_gbbf_**
- Production Method Groups: pmg_gbbf_**
- Script Values: <module>_**_value
- Scripted Buttons: <module>_**_button
- Scripted Effects: <module>_**_effect
- Scripted GUIs: <module>_**_sgui
- Scripted Progress Bar: <module>_**_progressbar
- Scripted Triggers: <module>_**_trigger
- State Traits: gbbf_state_trait_**
- Static Modifiers: modifier_<module>_**
- Subject Types: subject_type_gbbf_**
- Treaty Articles: gbbf_**
- Trigger Loc: <module>_**
- War Goals: gbbf_**

Variables should be handled with the following conventions:
- Prefix with the module the variable belongs to (i.e. gbbf_, grefm_, balkfm_, etc)
- If the variable is used to store a value, suffix it with "_var"
- If the variable is used in a boolean trigger (has_variable), suffix it using any of the following:
  "_started", "_completed", "_failed", "_happened", "_cooldown", "_tracker", "_target"
- If the variable is used to store a scope, suffix it with "_scope"
- Variable lists should be suffixed with "_list"
- Variable maps should be suffixed with "_map"
- Script containers should be suffixed with "_struct"

Other conventions:
- If a variable(s) is used only for a specific journal entry and its direct content, store the variable(s) in that journal
- If content is specific to a state region, avoid global variables and save variables to that state region

*Deviation from these systems is encouraged if it makes the object more readable or intuitive*