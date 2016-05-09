Welcome to the MrFish wiki!

### Introduction

Here you'll find a number of pages where I discuss the various stages of the development of this language. These pages will act as a view into my mind and understanding of the language as it develops into a more flushed-out concept. It will undergo rapid development, but this should not be of concern as many of the key ideas that will be implemented are the result of over a year of personal consideration in my mind. The best example of this is my custom solution to whitespacing, which I have _very_ recently completed in my thoughts, despite having conceptualized the core of it several months prior. This will be discussed further in Design Decisions.

### Statement

It should be noted that the sole purpose of this language is to _encourage and facilitate the creation of programs that are easily understood by beginners_.

It is for this reason that several uncommon decisions will be made, such as the removal of traditional "for loops". That said, several other highly common practices will remain due to lack of clear yet still concise alternatives. One such example of this would be the continuation of the traditional object property accessor `.` as well as the variable object property accessor `[i]`. These will be discussed in more detail under Design Decisions.

### Structure

The various pages will be structured as follows:

Initial Discussion - Here will be a short discussion of what exactly my language is attempting to do.

Design Decisions - Here will be a lengthy consideration of nearly all aspects of the language and what various options exists for each.



## Reflections

Overall, this actually felt like a success. The language visually seems understandable, and the decision to force named parameters at all times removes ambiguities like "new Circle(1, 0, -3, 'red')" and transforms them into extremely clear code like "new Circle with (radius = 1, x = 0, y = -3, color = 'red')". I'm quite confident on that front. Also, the whitespacing lends well to the language, along with the complete annhilation of semicolons and curly braces. There are no inline objects, as well as no nested objects (at least not ones defined in one expression) meaning programmers MUST create code that doesn't form extremely complex examples. To a certain extent, it did come out as something that one might learn easily enough, but I still stand by the fact that it is restrictive in the sense that it _must_ be to refrain from ambiguity, and for that reason ceases to be the easier language in the world to learn. But that was never the point. The point was to create a language that's easy to read, and I did that.

Chronology:

Step 1) Initial Language Design ... 1.5 weeks
Step 2) Grammar Creation ... 1 week
Step 3) Scanner Creation ... 1 week
Step 4) Scanner Tests ... 0.5 weeks
Step 5) Parser Definition/Creation ... 2 weeks
Step 6) Parser Tests ... 1 week
Step 7) Code Generation ... 2 weeks
Step 8) Code Tests ... 3 weeks