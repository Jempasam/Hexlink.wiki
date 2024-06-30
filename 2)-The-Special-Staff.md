# The Special Staff : Creating a custom spell-driven staff
![A special staff in multiple colors](https://github.com/Jempasam/Hexlink/blob/master/imgs/special_wand.gif?raw=true)
## What is it?
A Special Staff allows spellcasters to create staffs with personalized behavior. 

They contain a spell like an artifact, but unlike artifacts, they do not cast a spell when clicked. When a spellcaster clicks with it, their spell grid opens, and if they then draw a pattern, then the contained spell is called.
A special staff is therefore a type of artifact that calls a spell every time the user draws a pattern.

In addition to this, the spell is called, not with an empty stack but with a stack that contains the drawn pattern.

## How to create a special staff
You first have to craft a special staff using this recipe:

![The crafting recipe of the special staff](https://github.com/Jempasam/Hexlink/blob/master/imgs/spellstaffcraft.jpg?raw=true)

You can color it in the crafting table or by manifesting color spirits on it:

![The crafting recipe for coloring the special staff](https://github.com/Jempasam/Hexlink/blob/master/imgs/spellstaffcolor.jpg?raw=true)

Finally you can write a spell into the special staff using this pattern:

[IMAGE OF THE WRITE PATTERN]

## How do it work?
When you draw a symbol with the Special Staff, the spell written on it is cast. The spell is cast with its own stack as for an artifact but unlike an artifact, the stack is not empty at the start. The stack contains, from top to bottom: the drawn pattern, the current stack of the caster in a list.

Once the spell is executed, the final stack is read by the staff: the iota at the top should be a list that contains the caster's new stack, the iota below can be a number that indicates how the pattern was interpreted.

![A representation of how the stack is treated by the special staff](https://github.com/Jempasam/Hexlink/blob/master/imgs/specialstaff_schema.png?raw=true)
