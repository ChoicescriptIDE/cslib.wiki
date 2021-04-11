# References 

This article assumes a basic understanding of dereferencing values in ChoiceScript with the curly brace notation:
```
*temp my_real_var 5
*temp my_ref "my_real_var"
*set {my_ref} 10
${my_real_var} = 10
```

ChoiceScript's parameter passing ([wiki](https://choicescriptdev.fandom.com/wiki/Params)) is pass-by-value, which means that when you specify a variable as a parameter to a subroutine, the subroutine is receiving only a _copy_ of that variable's value -- not a reference to the variable itself. For the majority of use-cases, this is fine, and many cslib routines work happily on this principal.

If we want to adjust a variable outside of the scope of the routine, then we need to rely on our function's return value, stored in `cslib_ret`.

## The Problem

Below is a simple example of a call to our 'max' routine in cslib_number.
```
*temp highest_value 0
*gosub_scene number max 3 2 1 4 6
*comment this will be: '6'
*set highest_value cslib_ret
```
This works, but it's rather contrived and not a particularly useful example.

What's more likely, is wanting to find the highest of say, all of our stat variables, like so:
```
*temp highest_stat 0
*gosub_scene number max stat_str stat_dex stat_con stat_wis
*set highest_value cslib_ret
```
But, there's a problem here: cslib_ret can return the highest number, but how do we know which stat that number belonged to?
This is only useful if we want to know what highest stat VALUE is, but it doesn't tell us WHICH stat is the highest.

So, why not just make cslib_ret return the name of the variable? Well, as we mentioned above: cslib routine 'max' is only getting the values. It has no way of knowing where those values come from.

## The Solution
What we need to do instead then, is pass "references" to our variables, so cslib knows _where_ the values are coming from.
In fact, the `max_stat` routine in cslib_number does exactly that:

```
*temp highest_stat ""
*gosub_scene number max_stat "stat_str" "stat_dex" "stat_con" "stat_wis"
*set highest_value {cslib_ret}
${highest_value} = stat_something
```

Here, instead of passing the values to compare, we're passing the names of the variables. The cslib max_stat routine can then use ChoiceScript's curly brace notation to access the values 'by reference', and is able to link those values back to the name of the stat in question.


