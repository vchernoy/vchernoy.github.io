+++
date = "2017-08-02T07:29:43Z"
math = true
highlight = true
tags = ["multiplicative hashing", "hash functions", "prime", "goldan ratio", "gcd", "coprimes", "prime"]
title = "Multiplicative Hashing Functions -- Notes on Primes, Golden Ratio, and Evil"
draft = false

# Optional featured image (relative to `static/img/` folder).
[header]
image = ""
caption = ""

+++

## Introduction

Mapping partitions (or keys) to slices (or buckets) in a distributed or sharded system has a large impact on performance.
Different hash-based solutions for this problem exist; each has drawbacks.
The goal is to choose a hash function that is simple to implement and gives acceptable performance with as few collisions as possible.

The problem is defined as follows. Given a logical partition number $P$, compute the corresponding slice number $S = s(P)$.
Where $0 ≤ P < 2^{32}$, $0 ≤ S < M$, and $M$ denotes the table size (e.g. $M = 2^{14}$).
In our "binary" world, assumptions that input data (partition numbers) have uniform distribution are not always correct.
Therefore, the hash function $s: P \to S$ must be designed very carefully.
We want the patterns common in our partition numbers to spread across many slices.
Luckily, this field is well studied: well-known textbooks of Cormen's and Knuth's have a good introduction to this field.
The last one has more detail explanation; therefore, without hesitation, we make use of Knuth's book (Section 6.4.):
usually explaining in two paragraphs what the book is saying just in one sentence.

## Basic Ideas

A first approach is the division-remainder method with $M$ a power of 2:

$s(P) = P \bmod M$,

where $M = 2^{14}$ is the table size (number of slices). A variant is to take $M$ prime instead:

$s(P) = P \bmod M$,

where $M = 16411$ is a prime $> 2^{14}$. Both forms are called "Division Remainder Method". These notes focus on another method, the "Multiplicative Method":

$$f(P) = A \cdot P \bmod W$$

$$s(P) = f(P) \div (W \div M)$$

Where $W = 2^{32}$ -- the machine word, $M = 2^{14}$ -- the table size, $\div$ denotes an integer division, $W \div M = 2^{32 - 14} = 2^{18}$, $A = 2654435761$ -- some "magic" integer.
We will return to the choice of $A$ below. Taking the top 14 bits of $f(P)$ gives $0 ≤ s(P) < M$.

### Example of Hash Codes

| partition $P$ | dec $P$ | hex $P$ | binary $f(P)$ | binary $S$ | hex $S$ | dec $S$ |
|---------------|---------|---------|---------------|------------|---------|---------|
| $0$ | 0 | 00000000 | 00000000000000000000000000000000 | 00000000000000 | 0000 | 0 |
| $1$ | 1 | 00000001 | 10011110001101110111100110110001 | 10011110001101 | 278D | 10125 |
| $2$ | 2 | 00000002 | 00111100011011101111001101100010 | 00111100011011 | 0F1B | 3867 |
| $3$ | 3 | 00000003 | 11011010101001100110110100010011 | 11011010101001 | 36A9 | 13993 |
| $2^{14}-1$ | 16383 | 00003FFF | 01000000001101001100011001001111 | 01000000001101 | 100D | 4109 |
| $2^{14}$ | 16384 | 00004000 | 11011110011011000100000000000000 | 11011110011011 | 379B | 14235 |
| $2^{14}+1$ | 16385 | 00004001 | 01111100101000111011100110110001 | 01111100101000 | 1F28 | 7976 |
| $2^{14}+2$ | 16386 | 00004002 | 00011010110110110011001101100010 | 00011010110110 | 06B6 | 1718 |
| $2^{15}-1$ | 32767 | 00007FFF | 00011110101000010000011001001111 | 00011110101000 | 07A8 | 1960 |
| $2^{15}$ | 32768 | 00008000 | 10111100110110001000000000000000 | 10111100110110 | 2F36 | 12086 |
| $2^{15}+1$ | 32769 | 00008001 | 01011011000011111111100110110001 | 01011011000011 | 16C3 | 5827 |
| $2^{15}+2$ | 32770 | 00008002 | 11111001010001110111001101100010 | 11111001010001 | 3E51 | 15953 |
| $2^{30}-1$ | 1073741823 | 3FFFFFFF | 10100001110010001000011001001111 | 10100001110010 | 2872 | 10354 |
| $2^{30}$ | 1073741824 | 40000000 | 01000000000000000000000000000000 | 01000000000000 | 1000 | 4096 |
| $2^{30}+1$ | 1073741825 | 40000001 | 11011110001101110111100110110001 | 11011110001101 | 378D | 14221 |
| $2^{30}+2$ | 1073741826 | 40000002 | 01111100011011101111001101100010 | 01111100011011 | 1F1B | 7963 |
| $2^{31}-1$ | 2147483647 | 7FFFFFFF | 11100001110010001000011001001111 | 11100001110010 | 3872 | 14450 |
| $2^{31}$ | 2147483648 | 80000000 | 10000000000000000000000000000000 | 10000000000000 | 2000 | 8192 |
| $2^{31}+1$ | 2147483649 | 80000001 | 00011110001101110111100110110001 | 00011110001101 | 078D | 1933 |
| $2^{31}+2$ | 2147483650 | 80000002 | 10111100011011101111001101100010 | 10111100011011 | 2F1B | 12059 |
| $2^{32}-1$ | 4294967295 | FFFFFFFF | 01100001110010001000011001001111 | 01100001110010 | 1872 | 6258 |

### Implementation in C

The C examples use the unsigned integer types from `<stdint.h>` and assume 32-bit `unsigned int`. We start with division by a power of 2.

```c
const uint32_t M = 1u << 14;

uint32_t slice(uint32_t P) {
    return P & (M - 1);
}
```

For prime $M$:

```c
const uint32_t M = 16411;

uint32_t slice(uint32_t P) {
    return P % M;
}
```

The next function implements Multiplicative hashing:

```c
const uint32_t A = 2654435761u;

uint32_t slice(uint32_t P) {
    return (P * A) >> 18;
}
```

With $2^{14}$ slices, the multiplicative version takes just one unsigned multiplication and a logical shift. The multiplication wraps modulo $2^{32}$.

Details for Math Fans

In this section we describe properties of every approach. On analysis of the simple functions, we demonstrate the informal tools that we later apply to more complex functions. We hope that even non great fan of mathematics will be able to catch the main point.

## The Power of 2 is Evil

The first function we will consider is $s(P) = P \bmod 2^{14}$.
Let's recall some properties of this function.

Flipping any of the low 14 bits changes the slice. Flipping any higher bit leaves it unchanged, even for $P = 0$. For example, $s(0) = s(2^{14}) = 0$.
In our "binary" world, partitions differing in only one bit may be closely related. We would like to place them in different slices.
There are simple templates of partitions having the same hash-code.
For example, for any $i$ and $S$, partitions $P = S + 2^{14} \cdot i$ will be placed by the function to the same slice $S$.
From a "good" hashing, we are expecting not to have very common patterns, especially, of binary form.
But again, this function fails on this condition.

## The Art of Primes

The second function is $s(P) = P \bmod M$.
Where $M = 16411$.
Flipping bit $i$ changes $P$ by $±2^i$. The slice stays the same exactly when $M$ divides $2^i$. Thus any $M$ with an odd factor greater than one will separate all such pairs.
For example, $M = 15 · 12 · 97 = 17460$ (15 modules, 12 disks, 97 is a prime) is also "good".

Even for a prime $M$, all partitions of the form $P = S + M · i$ go to slice $S$. How common is this pattern? Knuth recommends to choose such $M$ that the following condition will not hold for any small integers $a$ and $j$: $r^j ≡ ± a \pmod M$. Where $r$ denotes the base of computation. From explanation of Knuth, the meaning of $r$ for our case is not too clear: whether $r=2$, $r=16$, or $r=256$? It seems the answer very depends on the type of input data.

By Knuth, if $r=2$, the chosen $M$ is not so good, since $M = 16411 = 2^{14} + 27$, and hence $2^{14} ≡ -27 \pmod M$. For $r=16$, we get that $16^4 ≡ -108 \pmod M$. For $r=256$, $256^2 ≡ -108 \pmod M$. 

Knuth explains that such $M$ may produce a hash code that is a simple composition of key digits (in $r$ base system). Instead of trying to understand this explanation, we will give some intuition. Working with numbers, a programmer usually chooses powers of 2 for sizes of structures and buffers (e.g., $2^{10}$ bytes). Then he defines the format of such data and introduces headers (e.g. the header size = 20 bytes). Hence, the size of data without the header becomes very close to the power of 2 (in our example, $2^{10} - 20 = 1004$). On the other hand, embedding this structure to an outer packet (assume the size of this outer header is 30 bytes) leads to the total size being also close to the power of 2 ($2^{10} + 30 = 1054$). Suppose we store records of $2^{14}$ bytes with a 27-byte header. Their starting offsets are exactly $16411$ bytes apart, so they all land in the same slice modulo $16411$. A stride of $2^{14}$ alone, on the other hand, visits every slice before repeating.

Another candidate is the prime $24571$, just below the midpoint between $2^{14}$ and $2^{15}$. Whether it helps depends on the actual strides.
The same caveat applies to $s(P) = (P \bmod N) \bmod M$. For $P < N$ this gives exactly the same result as $P \bmod M$.

## The Magic of Golden Ratio

We now present in details the multiplicative hashing. First, we discuss the properties of the function $f$: $f(P) = A · P \bmod W$.

Our multiplier $A = 2654435761$ has two useful properties. First, it is odd, so $\gcd(A,2^{32}) = 1$ and $f$ permutes all 32-bit words. Each slice gets exactly $2^{18}$ partitions over the full range.

Second, $A/W$ is close to the reciprocal of the golden ratio $\varphi$. The nearest integer to $W/\varphi$ is $2654435769$, eight more than the multiplier used throughout these examples.
Imagine the numbers from $0$ to $W-1$ arranged around a circle. Each successive partition moves us forward by $A$ positions, about $0.618$ of a turn. The top 14 bits tell us which of $2^{14}$ equal sectors we land in.

What happens if we flip bit $i$? We move forward or backward by $D_i = A · 2^i \bmod W$. Two positions in the same sector can be at most $2^{18}-1$ positions apart. For our multiplier, the smallest circular distance $\min(D_i, W-D_i)$ over $0 ≤ i < 32$ is $211681280$, at $i=17$. So every single-bit change moves us to a different slice.

Other patterns can still produce collisions. For example, $A · 364789 \equiv 1637 \pmod{2^{32}}$. All 161 partitions $P = 364789 · k$ for $0 ≤ k ≤ 160$ land in slice zero, since $160 · 1637 = 261920 < 2^{18}$.

## Invertibility

Many partitions share a slice. To recover a partition we also need its local identifier $Id$. How do we compute the pair $(S, Id)$ and reverse the mapping?

For the simplest function $s(P) = P \bmod 2^{14}$, the identifier is computed as follows: $Id = P \div 2^{14}$.
Then its inverse is $p(S, Id) = S + Id · 2^{14}$.
For prime $M$, the identifier is $Id = P \div M$ and the inverse function is $p(S, Id) = S + Id · M$.

For multiplicative hashing, split $f(P)$ into the high 14 bits $S$ and the low 18 bits $Id = f(P) \bmod 2^{18}$.
Since $B = 244002641$ satisfies $A · B \equiv 1 \pmod{2^{32}}$, we can put the bits back together and undo the multiplication.

$$p(S, Id) = ((S · 2^{18} + Id) · B) \bmod 2^{32}$$

The following functions use the same $A$ as the 32-bit multiplicative example above.

```c
const uint32_t B = 244002641u;

uint32_t identifier(uint32_t P) {
    return (P * A) & ((1u << 18) - 1);
}

uint32_t partition(uint32_t S, uint32_t Id) {
    return ((S << 18) | Id) * B;
}
```

## Big Numbers

Flipping bit $i$ of $P$ leaves all bits below $i$ in $f(P)$ unchanged. In particular, flipping bit 31 changes only the top bit of the slice. Does this mean more collisions?

Fix the low $32-x$ bits and vary the top $x$ bits. Write $P = L + k · 2^{32-x}$, where $0 ≤ L < 2^{32-x}$ and $0 ≤ k < 2^x$. The low $32-x$ bits of the product stay fixed. Its top $x$ bits are

$$((f(L) \div 2^{32-x}) + Ak) \bmod 2^x.$$

Since $A$ is odd, these bits run through every possible value exactly once. For $1 ≤ x ≤ 14$ all the partitions go to distinct slices. For $14 < x ≤ 32$ the full set of $2^x$ partitions puts exactly $2^{x-14}$ in each slice.

For 32-bit partitions we can also use a 64-bit product modulo $2^{64}$ and take the top 14 bits. This leaves 50 bits for the identifier. To reverse the mapping we would need a new $B$ satisfying $A · B \equiv 1 \pmod{2^{64}}$.

```c
const uint64_t A = UINT64_C(11400714819323198485);

uint64_t slice(uint64_t P) {
    return (P * A) >> 50;
}
```

### Example of Big Partitions

Returning to the 32-bit example, vary the top three bits of the partition. The top three bits of the slice take all eight values while the other eleven bits stay fixed.

| binary $P$ | hex $P$ | binary $f(P)$ | binary $S$ | hex $S$ | dec $S$ |
|------------|---------|---------------|------------|---------|---------|
| **000**10101010111010100100101011001 | 155D4959 | **100**01101010010011100011110001001 | **100**01101010010 | $2352$ | $9042$ |
| **001**10101010111010100100101011001 | 355D4959 | **101**01101010010011100011110001001 | **101**01101010010 | $2B52$ | $11090$ |
| **010**10101010111010100100101011001 | 555D4959 | **110**01101010010011100011110001001 | **110**01101010010 | $3352$ | $13138$ |
| **011**10101010111010100100101011001 | 755D4959 | **111**01101010010011100011110001001 | **111**01101010010 | $3B52$ | $15186$ |
| **100**10101010111010100100101011001 | 955D4959 | **000**01101010010011100011110001001 | **000**01101010010 | $0352$ | $850$ |
| **101**10101010111010100100101011001 | B55D4959 | **001**01101010010011100011110001001 | **001**01101010010 | $0B52$ | $2898$ |
| **110**10101010111010100100101011001 | D55D4959 | **010**01101010010011100011110001001 | **010**01101010010 | $1352$ | $4946$ |
| **111**10101010111010100100101011001 | F55D4959 | **011**01101010010011100011110001001 | **011**01101010010 | $1B52$ | $6994$ |


## Conclusion

With one multiply and one shift we can map a partition to a slice and keep the remaining bits as a local identifier. The mapping is reversible and gives every slice the same capacity. To see how evenly a particular workload uses that capacity, check the patterns in its partition numbers, especially the strides.

### Links and References

* T Cormen, Ch Leiserson, R Rivest, "Introduction to Algorithms", 1999
* D Knuth, "Sorting and Searching", volume 3 of "The Art of Computer Programming", 1973. Section 6.4
* Integer Hash Function, Thomas Wang
* Selecting a Hash Function, Scott Gasch
* Hash functions, Paul Hsieh
* Wikipedia: Hash Table -- sites Thomas Wang that the multiplicative hash has "particularly poor clustering behavior".
* Prime Double Hash Table, Thomas Wang -- the wrong proof.
* http://web.archive.org/web/19990903133921/http://www.concentric.net/~Ttwang/tech/primehash.htm
* Wikipedia: Talking Hash Table -- note that the proof is wrong, see "Info about multiplicative hashing is wrong" section.

