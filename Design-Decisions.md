## Initial Remarks
So my language will compile to Javascript. It's the immediate language that comes to mind when I think "flexible and non-restrictive". Flexible in that it's statically typed, and non-restrictive because it doesn't rely on whitespace. That said, I _will_ rely on whitespace because I'm aiming for clarity and cleanliness, and whitespace provides both of those things. Now, on to the parts of the language.

#### Declaration/Assignment

Examples of variable declarations are as follows:

`declare x = 8`

`declare y as new Circle with ( radius = 8, location = new point with (x = 0, y = -1), color = "red" )`

`declare z as 9`

`declare a = [ "show", "me", "the", "money", "!"]`


As can be inferred, variable declarations are defined by the use of the token `declare`, which I felt was the most "math-like", aside from `let`. But `let` didn't lend the same background. `let` could be mistaken for simple assignment, as if you're simply changing the value of the variable, not defining it for the first time. But you only ever "declare" something once. Function calls also use the keyword `with`, after which parameters are listed in parenthesis. `=` and `as` are interchangeable for declaration, but for assignment only `=` is allowed. Lists are contained by `[...]` and can be multi-line, however this will not use the coffeescript comma omission on new lines. Commas are always necessary, and no extra commas at the end will be tolerated.

Examples of assignment:

`x = 5`

`y = new Circle with ( radius = 9 )`

In case it isn't already clear, parameters are **always** named. This includes all built-in functions (which I'll be adding in incrementally, as I see fit, and programmers will be encouraged to use the completed ones. Technically speaking, all the usual ones from JS will still be visible but won't work due to the implementation of the named parameters).

#### Functions

You've already seen how function calls are handled, now for function declaration. It's pretty much equivalent to function calls (which was the whole point):

```

    function SayHi needs ( phrase ):
        Output with ( text = phrase )

    function Increase (value, amount = 1):
        provide value + amount

```

Output is one of the built-ins. It's effectively console.log. The only difference between function calls and declarations is the `need` vs `with` dilemma. I felt an extra word was needed to clarify just exactly what functions do. Or in this case, what they need. You can also provide default parameters. Instead of forcing them to be a long phrase like "x defaults to y", I felt keeping the traditional `x = y`. Additionally, instead of "return" the token is `provide`. It won't ever be implicit. In the future, I might allow inline functions like `function Increase (value, amount = 1): provide value + amount` but for now I'm leaning on consistency everywhere.

#### Comments

I'll keep it short. Here's a comment:

`x = 9             >> Right here`

No one, aside from those who are in Computer Science or possibly Mathematics, knows what a bit shift is. So why bother keeping the operator safe?

#### Types

Here's the big one. Types are similar to functions in that they are defined unlike normal variables. Here's an example:

```
    type Point:
        Creation needs (x, y):
            this.x = x
            this.y = y

        otherProperty: 5
        
        AsString needs ():
             provide "($(this.x), $(this.y))" 

    type Circle:
        Creation needs (radius = 1, location = new Point with (x = 0, y = 0), color = "white"):
            this.radius = radius
            this.location = location
            this.color = color

        AsString needs ():
             provide "I am a $(this.color) circle with radius $(this.radius) units centered at $(this.location)"

```

You might notice the AsString method used string interpolation. And, aside from the whole "value of" being a dollar sign, that's not clear right? Not necessarily. See, I'm designing this code so that it'll be viewed in Sublime. And I fully intend on making a Sublime highlighter for the language, meaning the interpolated parts will be lit up like a Christmas tree. Suddenly, it all becomes clear. The constructor is always defined with `Creation`. It just reads well. That's all. Finally, objects will extend other objects with `is`. So you might see `type Square is Rectangle:`


#### Objects

First and foremost, no object will ever be defined with the JS inline `{...}`. Nope. Not ever. Instead, objects will be defined using whitespace as follows:

```

    declare luke as properties:
        firstName: "Luke"
        lastName: "Skywalker"
        role: "Jedi"
        weight: 153

```

Very straightforward, aside from the fact that it adds a new keyword `properties`. `properties` is only used for object declaration, and this is the only way objects can be declared. End of story.

#### If Statements

It's your usual if:

```

    if (x equal_to y):
        >> stuff
    else if (x not_equal_to y):
        >> more stuff
    else:
        >> also stuff


```

But not your usual binary comparator. So let's go there!

#### Comparators

Yes, they will all use underscores. Because 1. I want full phrases instead of `==` or `>=` and 2. I want them to be single words to reduce complication on my end. So here's all of them listed out:

```

    equal_to
    not_equal_to
    greater_than
    less_than
    less_than_or_equal_to
    greater_than_or_equal_to

```

Let's push on into operators...


#### Operators

Moving right into it:

```

    or
    and
    not
    +, -, *, /
    mod
    ^
    -

```

`mod` was kept in because it genuinely is a unique operator that I felt should be included despite not being commonly understood. It'll be among the things in a short guide to programming (along with things like how scripted code runs top to bottom and such). I did discard a lot of operators. They, although useful, would either require too much explanation for them to be worthwhile, or were simply unnecessary. `^` was allowed, however, since it's actually fairly clear.


#### Loops

Also somewhat normal, aside from stuff done to make it read much better.

```

    foreach (value in object):
        >> stuff

    foreach (property of object):
        >> additional stuff

    while (condition):
        >> stuff!!!


```

You might notice a lack of the traditional `for(x = 0; x < whatever; x++)`. That's because it's not here. Gone. It doesn't read well at all. Instead, a built-in range function will be included that can be used to accomplish the same task when used with a foreach...in. There's also no do...while, but it's also still up in the air.


#### Literals

Let's just list out the accepted literals:

`1`

`1.0`

`1.0E10` (case doesn't matter, nor do you need it to be a float)

`true` `false`

`"strings"`

`["arrays"]`


No regex literals here. I'm still debating whether to include them at all. They don't ever read well. Not unless you know regexes, that is.


#### Property Accessors

I'm actually going to allow property accessors to stay as they are in ES5. Only because another way that is both concise and clear isn't yet known to me, and I'm actually quite content with how they look right now. If the code is written well, it should be possible to reason out what it is. Example:


```

    type Person:
        Creator needs (height, name = "Unnamed"):
            this.height = height
            this.name = name

    declare phil as new Person(height = 10, name = "Phil")

    Output with (text = "$(phil.name)'s height is $(phil.height)")

    declare list = ["row", "row", "row", "your", "boat"]

    foreach (index of list):
        Output with (text = "list[$(index)] = $(list[index])")

```

Nothing complicated. It should be worth noting that for now, I've stripped the possibility for whitespaced multi-tiered objects. Any object defined with whitespace cannot have further whitespace objects within it. For now. It somewhat ruins certain keywords. 