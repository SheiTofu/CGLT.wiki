# draw_rect (float x, float y, float xscale, float yscale, bool fill)

***

**remember, gamemaker draws from the top left**

float x: x position for rectangle's top left corner <br>
float y: y position for rectangle's top left corner <br>
xscale: scale of the rectangle's x <br>
yscale: scale of the rectangle's y <br>
fill: fill in the rectangle with a colour? <br>

***
apart of mathematics collection
***

Think of this method as an improvement to gamemaker's already existing: draw_rectangle, which makes use of two points. draw_rect imitates the rectangle variable found in C# in which the size of the rectangle must be included. Unfortunately, you cannot instantiate rectangles with this method.

## example
    draw_rect (30, 30, 1377, 768, false);    //this rectangle uses no fill
    draw_text (30, 30, "This text is drawn in the top left of the 16:9 box I just drew!");
    