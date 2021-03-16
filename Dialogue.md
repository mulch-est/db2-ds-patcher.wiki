### Lang
All in-game dialogue is defined in the chapterX_lang.str files. Each piece of dialogue is prefixed by two hex pairs: one for the cameo (see below) and one for the amount of characters within the dialogue (in hex).

(%), (^), (<), and (>) do not show up in game dialogue when edited in (this was tested using ascii editing, no tests done using hex)

### Command
chapterX_command.str files indicate whether dialogue triggers other dialogue. This is dictated similarly to normal dialogue files, but instead of using plain ascii, the following two commands are used: NONE, </goto:HEADER>. 

### Header
chapterX_header files indicate dialogue cameos as well as reference names for dialogue, which are referenced by the chapterX_command.str, as well as level.edat files with dialogue triggers. They look similar to chapterX_command.str files. Sample reference names include 01_01_BLOT_01 and 01_01_MISSION_02.

## Cameos
All in-game dialogue has a cameo to its left, indicating the character speaking. These cameos are defined in the chapterX_header.str files, with the following hex pairs indicating specific cameos:

00 - No cameo  
01 - Dr. Von Blot  
02 - Prof  
03 - Red Raydian (no arms)  
04 - Blue Raydian (arms)  
05 - Green Raydian (arms)  
06 - Yellow Raydian (no arms)  
07 - PINKY  
08 - Blob (red)  
09 - Blue Raydian (no arms)  
0A - Red Raydian (arms)  
0B - Orange Raydian (no arms)  
0C - Purple Raydian (no arms)  
0D - Green Raydian (no arms)  
0E - Mayor Raydian (orange)  
0F - Purple Raydian (arms)  
10 - Graydian  
11 - Yellow Raydian (arms)  
12 - de Blot  
13 - Orange Raydian (arms)  
14+ - No cameo  

## Text Colors
Text color is set in-game by the use of <c:0> tags. The tag causes all of the following text to be the indicated color.

<c:0> Default text (white)  
<c:1> White / Grey  
<c:2> Black / Grey  
<c:3> Red  
<c:4> Light Yellow  
<c:5> Grey / White  
<c:6> Black (Bold)  

## Text Symbols
Certain hex values within in-game dialogue register as special symbols.

08 - A Button  
0B - B Button  
7E - Lock (Ascii ~)  