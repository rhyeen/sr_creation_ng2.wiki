Points: 50
___
Assigned to: Ryan
___
Dependencies: NA
___
[Link to proposal]()

## User Story

As a user, I want to be able to mark locations on a world map and quickly jump to those locations from my location 's page.

## Description

* A world map icon exists on a location page. It directs to a new tab: the world map view.
* The world map view shows one of a list of world maps.  The default world map is determined by the location page.
    * If the location page has not set a default, the default of the next level of hierarchy location is used (i.e. if the inn location page does not have a default, the inn's town location is used, and so on up until a world map default is found).
    * Otherwise, the user is asked to choose a world map to view.
* The world map also shows a set of pins, with a highlighted pin on the location that was linked from. The location's highlighted pin is determined by the location page.
    * If the location page has not set its pin, and it is a location that can exist within a village, town, or city, it is defaulted to its village, town, or city (if any exist in the hierarchy).
    * Otherwise, the user is asked to place a pink on the world map.
* The user may enter "edit" mode, if he has permission to do so.
    * In edit mode, the user may click on a pin to gain more options, such as removing it, editing it, or moving it.
    * If not in edit mode, the user may click on a pin to navigate to that pin's page, if it is linked to a page.
* Editing a pin may change the pin icon, the title text, or the tooltip text.
* Additional icons can be placed on the map, and are saved for that location.  You may also link a pin to a page from this world view.
   * If a new page link is made with a pin on the map, that page's world map default's and pins are saved as the current map.
   * If a page link pin already exists for that location, the pin is locked to the position of that pin's preset location.  If the pin is moved, it moves the pin on the actual location's page.  A user must have EDIT permission on both pages to do so.