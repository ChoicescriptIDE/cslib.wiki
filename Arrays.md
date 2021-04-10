# Arrays

## About

This article assumes a basic understanding of how arrays are implemented and used in ChoiceScript ([wiki](https://choicescriptdev.fandom.com/wiki/Arrays)).

When creating and using variables with cslib, a number of additional conventions must be understood, and followed. These might seem like a bit of a bother at first, but we can assure you, they will make your life (and your game development) much easier in the long run.

## Size attributes

First up is the size attributes. Any cslib function that accepts an array may assume (by convention) that the array has both a _count and a _max attribute associated with it (if it doesn't, things will probably go BOOM 💥)

What do we mean by *attribute*? The ChoiceScript array syntax supports string references (`${stats["strength"]}`), as well as numerical indexes (`${characters[2]}`) (so they're more like objects or dictionaries, really -- if you're familiar with other programming languages). So an attribute (within this documentation) refers to an array like variable, that is suffixed by a string-like name, as opposed to a number. I.e. If we have a variable called `stats_strength`, then "strength" is an _attribute_ of the array 'stats'.

So, cslib expects every array to have two attributes: "max" and "count". These are usually styled as the '_max' and '_count' values in our documentation and code comments, in order to help distinguish them from the actual words 'max' and 'count'. We will continue to refer them as such from here.

### _max

The _max attribute is pretty straight forward: it denotes the number of array variables you have in your game. This is something most people would have to do in vanilla ChoiceScript anyway (as there's no length function for arrays), though they may not have called it _max.

This value is a CONSTANT and should never be changed (by the user _or_ cslib).

### _count

The _count attribute tells cslib how many of those array variables contains _useful data_. Because you can't dynamically "grow" arrays in ChoiceScript, it is common practice to create an array that is larger than what you initially need, so you can artificially grow its size overtime. OK, so why can't we use _max for this? Because quite simply, if you overwrite _max, then you've no reference to _reset_ it with. We could ask/expect CS users to store (and restore) this values themselves, but having a clear convention allows cslib to help diagnose any honest errors or mistakes.

cslib is permitted to modify _count up to _max, or down to 0, and will do so as necessary. Users of cslib shouldn't need to modify _count directly, but will likely want to reference it (along with _max). For the brave (or foolish?!), modifying _count can allow you to 'trick' cslib into thinking an array is shorter than it currently is, which may have its uses, just don't forget to set it back.


### Examples

Value Pop
```
*create my_arr_max 3
*create my_arr_count 3
*create my_arr_1 "Hello"
*create my_arr_2 "World"
*create my_arr_3 "!"

*comment remove the last value from the array
*gosub_scene cslib_array "my_arr" pop
*if my_arr_count < 3
  cslib modified _count for us!
*else
  *bug Well it should have done!
```

Value Push
```
*create my_arr_max 3
*create my_arr_count 2
*create my_arr_1 "Hello"
*create my_arr_2 "World"
*create my_arr_3 "!"

*comment check we have space left in the array before pushing
*if (my_arr_count < my_arr_max)
  *gosub_scene cslib_array "my_arr" pop
*else
  *goto not_enough_space
*if my_arr_count = 3
  cslib modified _count for us!
*else
  *bug Well it should have done!
```

## Global References

Whilst ChoiceScript supports both local (created by `*temp`) and global (created by `*create`) arrays, all of cslib's routines only support global arrays.