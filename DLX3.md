# Intro

This program is part of a series of *exact cover solvers* that
I'm putting together for my own education as I prepare to write Section
7.2.2.1 of *The Art of Computer Programming*. My intent is to
have a variety of compatible programs on which I can run experiments,
in order to learn how different approaches work in practice.

The basic input format for all of these solvers is described at the beginning
of program `DLX1`, and you should read that description now if you are
unfamiliar with it. Please read also the opening paragraphs of `DLX2`,
which adds *color controls* to nonprimary items.

`DLX3` extends `DLX2` by allowing the item totals to be
more flexible: Instead of insisting that each primary item occurs
exactly once in the chosen options, we prescribe an *interval* of
permissible values $[a_j \dots b_j]$ for each primary item $j$, and we find all
solutions in which the sum $s_1 + s_2 + \ldots + s_n$ of chosen options satisfies
$a_j\le s_j\le b_j$ for such $j$.
 
(In a sense this represents a generalization from sets to
*multisets*, although the options themselves are still sets.)

These bounds appear in the first *item-naming* line of input:
You can write $a_j : b_j$ just before the item name,
where $a_j$ and $b_j$ are decimal integers.
But $a_j$ and the colon can be omitted if $a_j=b_j$;
both can be omitted if $a_j=b_j=1$.

Here, for example, is a simple test case:

$$
\begin{array}{c}
a\\, B\\, 2:3.C\\, .\\, \\,X \\,Y\\
a B X:0 Y:0\\
a C X:1 Y:1\\
C X:0\\
B X:1\\
C Y:1
\end{array}
$$

The unique solution consists of options \.{A C X:1 Y:1}, \.{B X:1}, \.{C Y:1}.

There's a subtle distinction between a primary item
with bounds $[0\dts1]$ and a secondary item with no bounds, because
every option is required to include at least one primary item.

If the input contains no item-bound specifications, the behavior of {\mc DLX3}
will almost exactly match that of~{\mc DLX2}, except for having a
slightly longer program and taking a bit longer to input the options.

[{\it Historical note:\/} My first program for multiset exact
covering was {\mc MDANCE}, written in August 2004 when I was thinking
about packing various sizes of bricks into boxes. That program allowed
users to specify arbitrary item sums, and it had the same structure
as this one, but it was less general than
{\mc DLX3} because it didn't allow lower bounds to be less than upper bounds.
Later I came gradually to
realize that the ideas have many, many other applications.]

@ After this program finds all solutions, it normally prints their total
number on |stderr|, together with statistics about how many
nodes were in the search tree, and how many ``updates'' and
``cleansings'' were made.
The running time in ``mems'' is also reported, together with the approximate
number of bytes needed for data storage.
(An ``update'' is the removal of an option from its item.
A ``cleansing'' is the removal of a satisfied color constraint from its option.
One ``mem'' essentially means a memory access to a 64-bit word.
The reported totals don't include the time or space needed to parse the
input or to format the output.)


# Source

https://www-cs-faculty.stanford.edu/~knuth/programs/dlx3.w