   Removes [[World|World]]'s child by id. [[World.remove()|World.remove]] takes `id` as an argument, searches through `World.children` array, and deletes the first occurrence of `World.children[i]` where `World.children[i].id == id`. The second id is the argument that has been passed to the function.

   The function removes bullets from the `World` object.
---
##Parameters:
    id //The id of a bullet that needs to be removed.
---
##Returns:
    Nothing
---
##Called by:
    [[Bullet.prorotype.initialize|Bullet]]
---