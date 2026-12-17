+++
date = "2017-08-01T07:29:43Z"
math = true
highlight = true
tags = ["math","python", "recursion", "recursive functions", "gcd", "uniform distribution"]
title = "Perfect Distribution: GCD in Disguise"
draft = false

# Optional featured image (relative to `static/img/` folder).
[header]
image = ""
caption = ""

+++

I independently developed this algorithm around 2004–2005 while working on profiling, stress testing, and negative testing. Years later I learned that a nineteenth-century paper by E. B. Christoffel contains the same block-building idea, with the blocks read in the opposite direction.

Suppose we want to send 1,000 requests, 300 of them negative, and spread the negative requests evenly throughout the test. Sending 300 negative requests followed by 700 positive ones would give us the right totals and a very different workload.

Write a negative request as a `1` and a positive request as a `0`. Now the question is simple. How do we distribute $a$ ones among $n$ positions as evenly as possible?

## What does “evenly” mean?

Imagine running the test in a loop. We count the zeros between consecutive ones, including the gap from the last one back to the first. Here are two ways to place four ones in ten positions.

```text
1010100100    gaps  1, 1, 2, 2
1001010010    gaps  2, 1, 2, 1
```

In both patterns the gaps differ by at most one. But look at the first five positions and the last five. The first pattern splits the ones three to one. In the second pattern, **every five consecutive positions contain exactly two ones**, even across the boundary.

I'll call a distribution *perfect* if it contains exactly $a$ ones and any two cyclic windows of the same length contain counts of ones that differ by at most one. This property is called **balancedness**. We'll see why it determines the pattern up to rotation.

## Two more uses

**Text spacing.** Suppose a line has seven gaps between words and needs ten extra spaces. Put one extra space in each gap, then use `pd(3, 7)` to choose the three gaps that get a second one.

**Rate limiting and profiling.** To send 230 requests per second, divide each second into 100 slots of 10 milliseconds each. Send two requests per slot and use `pd(30, 100)` to choose the 30 slots that get a third request. Every ten consecutive slots then carry exactly 23 requests. This controls the sending schedule. Network delays can still change the order and timing of arrivals.

## Where Euclid comes in

For $a>0$, divide $n$ by $a$ to get a quotient $q$ and a remainder $r$, so $n=qa+r$. Start each of $a$ blocks with a one and fill the rest with zeros. Give each block $q$ positions. We still have $r$ positions left.

Which $r$ blocks should get an extra zero? That's our original problem again, this time with $r$ ones among $a$ positions. The arguments are exactly the ones in Euclid's algorithm for the greatest common divisor.

```python
def gcd(a: int, n: int) -> int:
    assert 0 <= a <= n

    res = n
    if a > 0:
        res = gcd(n % a, a)

    return res
```

Here is the same recursion building a distribution.

```python
def pd(a: int, n: int) -> list[int]:
    assert 0 <= a <= n

    res = [0] * n
    if a > 0:
        steps = pd(n % a, a)
        step = n // a
        ofs = 0
        for i in range(a):
            res[ofs] = 1
            ofs += step + steps[i]

    return res
```

For example, `pd(3, 10)` gives each block three positions and has one position left over. The recursive call `pd(1, 3)` returns `[1, 0, 0]`, so the first block gets the extra zero.

```text
pd(2, 10)    10000 | 10000                  1000010000
pd(3, 10)    1000  | 100 | 100              1000100100
pd(4, 10)    100   | 10  | 100 | 10         1001010010
pd(8, 10)    10 | 1 | 1 | 1 | 10 | 1 | 1 | 1    1011110111
```

The blocks account for all $qa+r=n$ positions, and each contributes a single `1`. When $a=0$ we simply return $n$ zeros, including the empty list when $n=0$.

The recursion has logarithmic depth for positive $a$ because it follows Euclid's algorithm. The array length drops by at least half every two calls. Adding up the lengths gives **$O(n)$ time and space**.

## Why the whole pattern is balanced

The key is to look at several consecutive blocks together. Suppose the recursive result is balanced. Then any $k$ consecutive blocks have total length $kq$ plus the number of extra zeros assigned to those blocks. These totals differ by at most one. Equivalently, the distance from a one to the one $k$ steps ahead varies by at most one.

Now suppose two windows of length $L$ contain at least $k+1$ ones and at most $k-1$ ones, respectively. Imagine repeating the pattern indefinitely.

- In the first window, the distance from the first one to the one $k$ steps ahead is at most $L-1$.
- Start at the last one strictly before the second window. The one $k$ steps ahead must lie beyond the window, at a distance of at least $L+1$.

That's a difference of at least two, which is impossible. Since the all-zero base case is balanced, the argument proves balancedness by induction.

## An exact one-liner

There's also a direct construction using integer arithmetic.

```python
def pd_mod(a: int, n: int) -> list[int]:
    assert 0 <= a <= n
    return [int((i * a) % n < a) for i in range(n)]
```

For $n>0$, the bit at position $i$ is the difference $\lfloor ia/n \rfloor - \lfloor (i-1)a/n \rfloor$. Subtracting $a$ from $ia$ takes us below the current multiple of $n$ exactly when the remainder is smaller than $a$.

A window of length $L$ therefore contains either $\lfloor La/n \rfloor$ or $\lceil La/n \rceil$ ones, since the intermediate terms cancel. Taking $L=n$ gives exactly $a$ ones.

The two methods can choose different starting points.

```text
pd(3, 10)        1000100100
pd_mod(3, 10)    1001001000
```

**Why must they agree up to rotation?** Average the counts over all $n$ windows of length $L$. Each one appears $L$ times, so the average is $La/n$. In any balanced pattern each count must therefore be the floor or ceiling of that average.

Let $S(j)$ count the ones in the first $j$ positions of the repeating pattern. Cut the cycle where $S(j)-ja/n$ is largest. This difference repeats every $n$ positions, so from that cut every prefix of length $L$ contains at most $La/n$ ones. It must contain exactly $\lfloor La/n \rfloor$. Those prefix counts determine every bit by subtraction. Thus all balanced patterns with the same totals are rotations of each other.

## The GCD is hiding in the output, too

Let $d=\gcd(a,n)$ for $n>0$. The pattern consists of exactly $d$ copies of a pattern whose length and number of ones are coprime.

```text
pd(3, 5)     10110
pd(6, 10)    10110 10110
pd(9, 15)    10110 10110 10110
```

In Python, `pd(a, n) == pd(a // d, n // d) * d`. Scaling both inputs by $d$ leaves every quotient unchanged and scales every remainder by $d$. The base case returns $d$ copies of the smaller all-zero list. On the way back up, each copy expands into the same sequence of blocks, preserving the starting point.

There can't be more identical copies. Their number would have to divide both the length and the number of ones.

## Christoffel's seven ones in 24 positions

In [*Observatio Arithmetica*](https://doi.org/10.1007/BF02420125), dated January 18, 1874, E. B. Christoffel asks a question about remainders. His second example on page 149 starts with 7. Keep adding 7, taking the remainder modulo 24 each time.

```text
7 14 21 4 11 18 1 8 15 22 5 12 19 2 9 16 23 6 13 20 3 10 17 0
```

Christoffel writes `c` when the next remainder is larger and `d` when it is smaller. The first three steps are `7 → 14 → 21 → 4`, so he starts with `ccd`. The last step takes us from 0 back to 7. If we write `0` for `c` and `1` for `d`, we can compare his period $P$ directly with the output of the Python code.

```text
Christoffel's P    001001000100 100010010010
pd(7, 24)          100010010010 001001000100
```

Swap the two halves and the rows agree. That's a rotation by 12 positions. What surprised me more was how closely the **construction** matches the recursion.

### Reading the blocks backward

In [§§6–7 of the original paper](https://archive.org/download/crossref-pre-1909-scholarly-works/10.1007%252Fbf02419289.zip/10.1007%252Fbf02420125.pdf#page=4), Christoffel builds longer words from shorter ones using the coefficients of a continued fraction. For $7/24$ those coefficients come straight from the three divisions our code performs.

```text
24 = 3 × 7 + 3      pd(7, 24) calls pd(3, 7)
 7 = 2 × 3 + 1      pd(3, 7)  calls pd(1, 3)
 3 = 3 × 1 + 0      pd(1, 3)  calls pd(0, 1)
```

The quotients give $7/24 = 1/(3 + 1/(2 + 1/3))$. At a step with quotient $q$, a bit from the smaller problem selects a block of length $q$ or $q+1$. Here are the two rules in binary, with $0^k$ meaning $k$ zeros.

| Bit | Christoffel's substitution | Block in `pd` |
| --- | --- | --- |
| `0` | $0^{q-1}1$ | $1 0^{q-1}$ |
| `1` | $0^q 1$ | $1 0^q$ |

For example, when $q=3$, Christoffel's blocks are `001` and `0001`. Mine are `100` and `1000`. Start both rules from the same single zero and expand as the recursive calls return.

```text
           Substitutions from 0       pd
base       0                          0
q = 3      001                        100
q = 2      0101001                    1001010
q = 3      001000100100010010010001   100010010010001001000100
```

Each row contains two words that are exact reversals. If the input bits arrive in reverse order, so do their blocks. Reversing each block as well reverses the entire word.

The left column isolates the substitution rule. Christoffel uses a separate convention for assembling his period $P$, which is why the first comparison shows a rotation. Tom Brown gives the substitutions in modern notation in [*Descriptions of the Characteristic Sequence of an Irrational*](https://doi.org/10.4153/CMB-1993-003-6) (1993, p. 16, Definition 3 and Fact 1).

## Related work

John Ellis, Frank Ruskey, Joe Sawada and Jamie Simpson give a recursive construction for coprime parameters in [*Euclidean Strings*](https://www.socs.uoguelph.ca/~sawada/papers/euclid.pdf#page=5) (2003, Lemma 2). They use subtraction and two operations on strings of integers. A [preliminary version](https://webhome.cs.uvic.ca/~ruskey/Publications/Euclid/EuclidString.html) was presented in July 2000.

Where I wanted to schedule requests, Erik Bjorklund wanted to schedule accelerator pulses. He described that problem in *The Theory of Rep-Rate Pattern Generation in the SNS Timing System* (2003, Los Alamos technical note SNS-NOTE-CNTRL-99). Read a one as a drum stroke and a zero as a rest, and you get a *Euclidean rhythm*. Godfried Toussaint explores this connection in [*The Euclidean Algorithm Generates Traditional Musical Rhythms*](https://cgm.cs.mcgill.ca/~godfried/publications/banff-extended.pdf) (2005).

The same arithmetic decides when to step along the other axis while drawing a line on a pixel grid, or when to add an extra day to a calendar. See Mitchell Harris and Edward Reingold's [*Line Drawing, Leap Years, and Euclid*](https://reingold.co/bresenham.pdf) (2004).

In combinatorics on words, the floor differences above generate a *mechanical word*. For coprime counts, starting with the first difference from $i=0$ to $i=1$ gives a lower *Christoffel word*.

## A slower version using subtraction

We can also follow Euclid one subtraction at a time.

```python
def gcd(a: int, n: int) -> int:
    assert 0 <= a <= n

    res = n
    if a > 0:
        b = n - a
        if b > a:
            res = gcd(a, b)
        else:
            res = gcd(b, a)

    return res
```

When there are more zeros than ones, insert a zero after every one in the smaller pattern. Otherwise, start a block with a one for each entry of the smaller pattern and append a zero whenever that entry is one.

```python
def pd(a: int, n: int) -> list[int]:
    assert 0 <= a <= n

    res = [0] * n
    if a > 0:
        ofs = 0
        b = n - a
        if b > a:
            arr = pd(a, b)
            for i in range(b):
                res[ofs] = arr[i]
                ofs += 1 + arr[i]

        else:
            arr = pd(b, a)
            for i in range(a):
                res[ofs] = 1
                ofs += 1 + arr[i]

    return res
```

For `pd(1, n)`, this version allocates lists of lengths $n, n-1, \ldots, 1$ before returning. It takes quadratic time and space and can hit Python's recursion limit. The modulo version handles all those subtractions in one step.
