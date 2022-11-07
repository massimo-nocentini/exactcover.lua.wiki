# Intro

This program generates `DLX3` data that finds all **reduced
dissections** of an $m \times n$ rectangle into subrectangles.

The allowable subrectangles $[a \dots b]\times[c \dots d]$ have
$0 \le a < b \le m$, $0 \le c < d\le n$;
so there are ${m+1\choose 2}\cdot {n+1\choose 2}$ possibilities.

Furthermore we require that every $x\in(0\dots m)$ occurs at least
once among the $a$'s; also that every $y\in(0\dots n)$ occurs at least
once among the $c$'s. (Otherwise
the dissection could be collapsed into a smaller one, by leaving out
that coordinate value.)

I hacked this program from `MOTLEY-DLX`, because I thought of
that one first --- although logically speaking, this one is simpler
and I probably should have considered it earlier.

# Tests

# $3 \times 4$ rectangle

The main primary columns \.{$jk$} ensure that
cell $(j,k)$ is covered, for $0\le j < m$ and $0\le k < n$.
And there are primary columns
\.{x$a$} and \.{y$c$} for the at-least-once conditions.

I also include primary columns \.{x$ab$} and \.{y$cd$};
these are unrestricted, so they don't affect the number of
solutions. They are, however, useful for compressing
the output because they name the subrectangles of a solution.

The required items

```
00 01 02 03 10 11 12 13 20 21 22 23 1:4|x1 1:4|x2 1:3|y1 1:3|y2 1:3|y3 0:4|x01 0:4|x02 0:4|x03 0:4|x12 0:4|x13 0:4|x23 0:3|y01 0:3|y02 0:3|y03 0:3|y04 0:3|y12 0:3|y13 0:3|y14 0:3|y23 0:3|y24 0:3|y34
```

and the options

```
 00 x01 y01
 00 01 x01 y02
 00 01 02 x01 y03
 00 01 02 03 x01 y04
 01 y1 x01 y12
 01 02 y1 x01 y13
 01 02 03 y1 x01 y14
 02 y2 x01 y23
 02 03 y2 x01 y24
 03 y3 x01 y34
 00 10 x02 y01
 00 01 10 11 x02 y02
 00 01 02 10 11 12 x02 y03
 00 01 02 03 10 11 12 13 x02 y04
 01 11 y1 x02 y12
 01 02 11 12 y1 x02 y13
 01 02 03 11 12 13 y1 x02 y14
 02 12 y2 x02 y23
 02 03 12 13 y2 x02 y24
 03 13 y3 x02 y34
 00 10 20 x03 y01
 00 01 10 11 20 21 x03 y02
 00 01 02 10 11 12 20 21 22 x03 y03
 00 01 02 03 10 11 12 13 20 21 22 23 x03 y04
 01 11 21 y1 x03 y12
 01 02 11 12 21 22 y1 x03 y13
 01 02 03 11 12 13 21 22 23 y1 x03 y14
 02 12 22 y2 x03 y23
 02 03 12 13 22 23 y2 x03 y24
 03 13 23 y3 x03 y34
 10 x1 x12 y01
 10 11 x1 x12 y02
 10 11 12 x1 x12 y03
 10 11 12 13 x1 x12 y04
 11 x1 y1 x12 y12
 11 12 x1 y1 x12 y13
 11 12 13 x1 y1 x12 y14
 12 x1 y2 x12 y23
 12 13 x1 y2 x12 y24
 13 x1 y3 x12 y34
 10 20 x1 x13 y01
 10 11 20 21 x1 x13 y02
 10 11 12 20 21 22 x1 x13 y03
 10 11 12 13 20 21 22 23 x1 x13 y04
 11 21 x1 y1 x13 y12
 11 12 21 22 x1 y1 x13 y13
 11 12 13 21 22 23 x1 y1 x13 y14
 12 22 x1 y2 x13 y23
 12 13 22 23 x1 y2 x13 y24
 13 23 x1 y3 x13 y34
 20 x2 x23 y01
 20 21 x2 x23 y02
 20 21 22 x2 x23 y03
 20 21 22 23 x2 x23 y04
 21 x2 y1 x23 y12
 21 22 x2 y1 x23 y13
 21 22 23 x2 y1 x23 y14
 22 x2 y2 x23 y23
 22 23 x2 y2 x23 y24
 23 x2 y3 x23 y34
```

are consumed by `DLX3` solver that returns

```
(60 options, 33+0 items, 446 entries successfully read)
Altogether 2161 solutions, 13456+1834771 mems, 73816 updates, 0 cleansings, 8616 bytes, 23572 nodes.
```

# Source

See https://www-cs-faculty.stanford.edu/~knuth/programs/redrect-dlx.w for the full content.