# Arrays

This article assumes a basic understanding of how arrays are implemented and used in ChoiceScript ([wiki](https://choicescriptdev.fandom.com/wiki/Arrays)).

## Recap

Arrays

## CSLIB Conventions

When creating and using variables with cslib, a number of additional conventions must be understood and followed. These might seem like a pain at first, but we can assure you, they will make your life (and your game development) much easier in the long run.

### Size attributes

First up is the size attributes. Any cslib function that accepts an array may assume (by convention) that the array has both a _count and a _max attribute associated with it.

What do we mean by *attribute*? The ChoiceScript array syntax supports string references (`${stats["strength"]}`), as well as numerical indexes (`${characters[2]}`) (so they're more like objects or dictionaries, really -- if you're familiar with other programming languages). So an attribute (within this documentation) refers to an array like variable, that is suffixed by a string-like name, as opposed to a number. I.e. If we have a variable called `stats_strength`, then "strength" is an _attribute_ of the array 'stats'.

So, cslib expects every array to have two attributes: "max" and "count". These are usually styled as the '_max' and '_count' values in our documentation and code comments, in order to help distinguish them from the actual words 'max' and 'count'.


| Attribute | Purpose | Usage |
| --------- | ------------- | ----- |
| _count    | denotes the CURRENT size of the array  | This value is a CONSTANT -- that means it should never change. |
```
*create my_arr_max 3
*create my_arr_count 3
*create my_arr_1 "Hello"
*create my_arr_2 "World"
*create my_arr_3 "!"
```

_max
_count

In addition to 

* Declare the fo
