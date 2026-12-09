# Why Humanizer cares about style

When you open a source file, you start looking for your place in it. A margin gives you the outline. A gap tells
you where one part ends and another begins. Two values in the same column invite you to compare them. These
small clues let you grasp the shape of the work before you have followed every operation. That first reading
belongs to a person, and it matters all the more when a generator or a coding agent can write the file in a
fraction of the time it takes someone to review it.

## The shape of what belongs together

A blank line gives a group of related statements the same breathing room a paragraph has on the page. Within
the group, the left margin lets the eye follow the thread and see when the source steps into a smaller group.
Each language has its own way to show those boundaries. Some mark them with punctuation or words, while others
give the spacing itself a meaning. The layout can use those cues to show where a long statement continues and
which parts deserve to be read together. A natural place to break a long expression is often between its main
ideas, where the reader would pause to make sense of it anyway.

Once the eye can find a group, it can start to compare what's inside it. Names and labels usually read well
from a common left edge. For whole numbers, putting the units digits beneath each other makes a column easier
to read. Fractional values get the same benefit at the decimal point. A map brings those ideas together. The
keys give the eye a path down the page, and a second column lets it compare their values. If an entry needs
several lines, keeping its value close and giving it a consistent place beneath the key carries the relationship
forward.

## Give meaning room to survive

Often the person writing the code knows which relationships matter most. An unexpected column may connect values
from two different expressions. A comment may explain why a particular branch exists, and a string may already
contain the spaces and breaks a reader of the program's output will see. A good formatter can work around
those choices. Where the source offers a clear repair, a small edit keeps attention on the change that brought
the reader there. It also leaves more room for someone else to work nearby, so routine formatting is less
likely to cause a merge conflict. Where the layout leaves a real choice, a diagnostic gives the author a chance
to make it. When repairs keep undoing each other, leaving the source as it was keeps an unsettled layout out
of the merge.

Each language implementation starts from the same principles and applies them to the source it understands.
[Formatting principles](principles.md)
