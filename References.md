# References 

This article assumes a basic understanding of dereferencing values in ChoiceScript with the curly brace notation:
```
*temp my_real_var 5
*temp my_ref "my_real_var"
*set {my_ref} 10
${my_real_var} = 10
```

ChoiceScript's parameter passing ([wiki](https://choicescriptdev.fandom.com/wiki/Params)) is pass-by-value, which means that when you specify a variable as a parameter to a subroutine, the subroutine is receiving only a _copy_ of that variable's value -- not a reference to the variable itself. For the majority of use-cases, this is fine, and many cslib routines work happily on this principal.

However, if we want to adjust a variable outside of the scope of the routine, then we need to rely on our function's return value, stored in `cslib_ret`.

## The Problem

But why would we ever need to that?
Well, below is a simple example of a call to 'max' in cslib_number, to help us determine our player's highest stat.
```
*temp highest_stat 0
*gosub_scene number max stat_str stat_dex stat_con stat_wis
*set highest_value cslib_ret
```
But, there's a problem here: cslib_ret can return the highest NUMBER, but how do we know which stat that number belonged to?
This is only useful if we want to know what the highest stat VALUE is. It doesn't tell us WHICH stat is the highest.

So, why not just make cslib_ret return the name of the variable? Well, as we mentioned above the cslib routine 'max' is only getting the values. It actually has no way of knowing where those values come from.

## The Solution
What we need to do instead then, is pass "references" to our variables, so cslib knows _where_ the values are coming from.
In fact, the `max_stat` routine in cslib_number does exactly this:

```
*temp highest_stat ""
*gosub_scene number max_stat "stat_str" "stat_dex" "stat_con" "stat_wis"
*set highest_value cslib_ret
${highest_value} = stat_something
Largest value: ${{highest_value}}
```

Here, instead of passing the values to compare, we're passing the names of the variables. The cslib max_stat routine can then use those names with ChoiceScript's curly brace notation to access their values 'by reference'. This allows it to map the numbers to variables, and return the name of the variable, which itself can be dereferenced back in the original scene in order to also get the value.


