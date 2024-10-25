**NOTE:** This feature has changed slightly. This module now uses the [Tagger](https://github.com/fantasycalendar/FoundryVTT-Tagger) Module to identify rooms/areas on a scene. The methods are relativity the same with a slight modification which will be called out below.

If you have a random encounter that only needs to happen within a specific area or room within a scene you can use the drawing tools to create a room/area.
  * (NEW METHOD) - Make sure to add a tag name to the drawing. Random Encounters will check the tag name to find the room/area to check if Player Characters are within the room.
  * (OLD METHOD) - Make sure to name the drawing, Random Encounters will check for use the name to find the room/area to check if Player Characters are within the room.

**NOTE:** if no player characters are within a room and you trigger a random encounter, either by hitting the hot key or the specified time is reached, no chat box will be displayed.

## RollTable
![image](https://github.com/user-attachments/assets/e4d1353f-4178-48c8-9782-d459fb7961de)


Defined three room Random Encounter RollTables.

## Room/Area Drawings
![image](https://github.com/user-attachments/assets/04a8ab7f-1f63-48c3-94cc-c30c9b796288)

Use the drawing tools to create a drawing, Random Encounter can use either the Rectangle, Ellipse, or Polygon drawings to determine the area/room trigger.

### New Method with Tags
![image](https://github.com/user-attachments/assets/1b9b4f5a-aed1-4d44-9bfa-e257d41b98d9)

Add a tag name to the Tagger entry box, make sure to click on the `Add tags` button before closing the window. See the [Tagging ReadMe](https://github.com/fantasycalendar/FoundryVTT-Tagger?tab=readme-ov-file#dialogs) for more information.

### Old Method with Labels
![image](https://github.com/user-attachments/assets/a585d595-be9e-4a91-9ee7-ea47caa3c761)

Make sure to name the drawing using the Text Label settings. This will be used to tie back to the Random Encounter.

## Random Encounter Settings
![image](https://github.com/user-attachments/assets/17a8fd86-c418-4d87-94cb-90609613b486)

When creating a Room Random Encounter, make sure to specify in the `Room` option any number of rooms (comma separated list) to check. The module will check if any player character tokens are within the defined rooms that match.

### New Method with Tags
Make sure that the room names listed match exactly to the defined drawing tags

### Old Method with Labels
Make sure that the room names listed match exactly to the defined drawing Lable

## Trigger Random Encounter
![image](https://github.com/user-attachments/assets/99d758f6-f652-4a49-9aad-8ac6b9aa83de)

Rolling for a random encounter in a single room