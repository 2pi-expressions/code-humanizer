# The story behind Code Humanizer

I've dealt with formatting both personally and at work. With too little
agreement, the same style questions come up again and again. With too much
mechanical enforcement, a tool can undo choices someone made to help the next
reader. There are source control costs on both sides. Consistency can cut down
on formatting-only changes, and a broad reformat can create a noisy diff or a
merge conflict in code nobody meant to touch.

I kept coming back to what I'd seen in publishing. A house style gives readers
something familiar, and there's still room for an editor or designer to make a
page easier to follow. I've used that same principle in software and built
tools around it more than once. Code Humanizer gives it a home. The concern
about diffs and merges is very much part of the work. What I wanted to put
first was the experience of the person reading the code.
[Why Code Humanizer exists](why.md)

## Why I tried building it with AI

What's changed is how often we have to read source produced by a tool, and how
quickly it can arrive. AI adds to that pressure, and the need to understand
what the code does is familiar from before. Plenty of good projects already
deal with formatting. I wanted to share a particular way of approaching it
because I think the distinction matters more now.

AI also changed what I could afford to do about it. I could revisit ideas I'd
already put to work, improve them and write the guidance in the time I had.
Making them useful and available to other people started to look well worth
that investment.

## The work of making the rules trustworthy

I deliberately set aside time to combat slop and catch less obvious quality
problems. This is the umbrella project, so the work here was to make the intent
clear enough to argue with and precise enough to implement. The principles say
what a repair has to preserve, when an automatic edit is justified, and what an
implementation should be able to show after making one.
[Read the formatting principles](principles.md)

I wanted people and agents to be able to tell why a layout helps and when a
proposed repair calls for judgment. The explanations and examples give those
decisions somewhere to start. Each language implementation has to run those
rules on actual source, show what its repairs preserve, and make its own tools
available. I paid closest attention to the main design choices. My personal
line-by-line review of the implementations has covered part of the source.
[How layout helps people read code](style.md)

## What I hope people take from it

What matters to me is whether someone can sit down with a patch and see what
changed. That's true of a patch written by hand, and it gives someone who's
curious about AI a way to judge a generated patch for themselves. If you're
already working with agents, you can ask them to explain a change against the
same rules you'd use in an ordinary review and see where you still need to make
the call.

Most of my experience with these ideas is in Java. I'd like to see what carries
over to Rust, Python, JavaScript, TypeScript or Go, and where the language
calls for a different approach.

## A shared home for the work

I use these ideas in my own Java work and expect to come back to the project
when I see something that needs changing.

I’d be grateful for feedback and contributions. The 2π Expressions profile
explains why I wanted a common home for this work.
[About 2π Expressions](https://github.com/2pi-expressions)
