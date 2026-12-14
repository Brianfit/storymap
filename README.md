# storymap

A simple javascript and HTML5 canvas page for filling in a "Hero's Journey" story map and creating an 
image you can then download and distribute. 

The Hero's Journey is one of the most common story arcs in the world and one which can 
be useful for <strong>creating a simple schematic to explain an activist campaign to fundraisers, 
communicators, and political operatives</strong>. If everyone understands the monster you're fighting, 
the values you're expressing, the moral you're working towards, the broken world you're trying to fix, 
the vision of a healed world you're trying to deliver, and the hero that's going to deliver it, you can 
simplify many of the routine tasks of running a campaign and present a more consistent and effective 
public profile.<br /><br /><strong>Instructions:</strong> Fill out the fields below the image with your story's 
elements. When you click 'Submit' the fields will appear in the image. 

All done? Click the 'Take Snapshot' button to generate an image you can download.

## Version 2

- New background artwork (`storymap-template.jpg`) with the optional extra characters: The Mentor's Mentor (the bird) and Our Role.
- Both optional fields are marked "optional" in the form. Leave The Mentor's Mentor empty and the bird disappears from the map.
- All text on the map is set in Yeseva One (`fonts/YesevaOne-Regular.ttf`, SIL Open Font License).
- One body size and one heading size are used across the whole map. The size shrinks only as far as the fullest box needs, so a map of a few words looks bold and a map full of long answers still fits.
- Character limits are the `maxlength` values on the form inputs. The drawing code reads them from the form, so change them in one place.
- Our Moral sits above Our Values, and the three values share one line.
- `mobile.html` is a phone friendly version that uses the same drawing code: a single column form with character counters, a full size viewer you can pan and pinch, and a Save or share image button.

To change where text goes on the map, edit the `BOXES` list near the top of the script in `index.html` (and `mobile.html`, which carries its own copy of the drawing code).

## To Do

Aesthetics: font, size, and color selectors would still help.
