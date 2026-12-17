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

I developed this algorithm while working on profiling, stress testing, and negative testing. Suppose we want to send 1,000 requests, 300 of them negative, and spread the negative requests evenly throughout the test. Sending 300 negative requests followed by 700 positive ones would give us the right totals and a very different workload.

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

## Related work

The same question comes up in music. Read a one as a drum stroke and a zero as a rest, and you get a *Euclidean rhythm*. Erik Bjorklund studied pulse scheduling in *The Theory of Rep-Rate Pattern Generation in the SNS Timing System* (2003). Godfried Toussaint connected this construction to traditional rhythms in *The Euclidean Algorithm Generates Traditional Musical Rhythms* (2005).

In combinatorics on words, the floor differences above generate a *mechanical word*. For coprime counts, starting with the first difference from $i=0$ to $i=1$ gives a lower *Christoffel word*. A similar integer remainder trick appears in Bresenham's line drawing algorithm, where the decision is when to step along the other axis.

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
