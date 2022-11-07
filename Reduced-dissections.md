# Intro

This program generates `DLX3` data that finds all **reduced
dissections** of an $m \times n$ rectangle into subrectangles.

The allowable subrectangles $[a \dots b]\times[c \dots d]$ have
$0 \le a < b \le m$, $0 \le c < d\le n$;
so there are ${m+1\choose 2}\cdot {n+1\choose 2}$ possibilities.

Furthermore we require that every $x\in(0\dtos m)$ occurs at least
once among the $a$'s; also that every $y\in(0\dtos n)$ occurs at least
once among the $c$'s. (Otherwise
the dissection could be collapsed into a smaller one, by leaving out
that coordinate value.)

[I hacked this program from `MOTLEY-DLX`, because I thought of
that one first --- although logically speaking, this one is simpler
and I probably should have considered it earlier.]


# Source

See https://www-cs-faculty.stanford.edu/~knuth/programs/redrect-dlx.w for the full content.