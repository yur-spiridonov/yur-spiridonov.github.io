---
layout: post
title: "Comparing floating-point numbers by their codes"
date: 2026-12-24
author: Iouri Spiridonov
tags: [IEEE754, floating-point, comparison, ULP]
---

In May I wrote a post here on [why epsilon is not a solution](/2026/05/17/floating-point-comparison/) for comparing floating-point numbers. Its main idea still stands: the comparison threshold should not be tuned to the magnitude of the numbers, it should follow from the representation of the number itself. Since then I have brought this idea down to a simple and verifiable method — comparison by codes — and written a small library that implements it. That is what this post is about.

## The idea

A double occupies 64 bits: sign, exponent and significand. The same 64 bits can be read as a single integer. I call it the **code of the number**. For numbers of the same sign the codes are ordered in the same way as the numbers themselves, and the codes of two adjacent representable numbers differ by exactly 1. This also holds at a power of two: when the significand overflows, a one is carried into the exponent field, and the code still increases by 1.

![Codes of three adjacent numbers at the boundary 1.0](/assets/codes-at-1.0.svg)

Numbers of different signs are never equal, including +0 and −0. For numbers of the same sign one could require the codes to coincide exactly, but the results of computations often differ in the last digit. For example, in double the codes of 0.1 + 0.2 and 0.3 differ by 1. Therefore numbers are treated as equal if the difference of their codes does not exceed some **threshold**.

## What ULP<sub>K</sub> is

Let us write a number as an integer with a scale: x = ±K · 2^q, where K is an integer coefficient and 2^q is the weight of its least significant digit. The unit of the least significant digit of K, i.e. the integer 1, I denote **ULP<sub>K</sub>**. The index K distinguishes this notion from the classical ulp(x). The classical ulp(x) is the weight of the least significant digit computed from the magnitude of the number. ULP<sub>K</sub> is a property of the representation: its weight 2^q is already written in the number and need not be computed. Within one scale a difference of codes N is N in units of ULP<sub>K</sub>.

**Why the threshold is 1.** A stored number is the result of rounding, so it is not a point but an interval: all real numbers in it round to this stored number. The interval of a number with code c extends halfway to its neighbours — the numbers with codes c − 1 and c + 1 — including at the boundary of a scale. Therefore the intervals of adjacent numbers touch, while between the intervals of numbers whose codes differ by 2 lies the interval of a third number. The intervals of two numbers coincide or touch if and only if the difference of their codes does not exceed 1. This is the only threshold that follows from the format itself. Any other threshold comes from outside — for example, from a preliminary (or assumed) estimate of the computation error — and is set explicitly. For example, the difference 1.1 − 1.0 in double differs from 0.1 by 6 ULP<sub>K</sub>, and for such a case the programmer may set a threshold of 6.

## The areEqual function

The function `areEqual` is built on this:

```cpp
bool areEqual(double a, double b, uint64_t max_ulps = 1)
{
    int64_t bits1, bits2;
    std::memcpy(&bits1, &a, sizeof(double));   // code of the number a
    std::memcpy(&bits2, &b, sizeof(double));   // code of the number b

    if ((bits1 < 0) != (bits2 < 0)) return false;  // different signs: never equal

    int64_t diff = bits1 - bits2;
    if (diff < 0) diff = -diff;
    return (uint64_t)diff <= max_ulps;           // difference of codes within the threshold
}
```

If the third parameter is not given, the threshold is 1: `areEqual(a, b)` is the same as `areEqual(a, b, 1)`. A different threshold, for example 4, is set by the programmer explicitly: `areEqual(a, b, 4)`.

## Where the methods diverge

For the same difference of codes, comparison by codes (`areEqual`) gives the same answer at any scale. Relative comparison |a − b| ≤ ε · max(|a|, |b|) answers differently in three places:

- **Scale boundary.** For 1.0 and the number 1 − 2⁻⁵², with one more representable number between them, relative comparison answers “equal”, and `areEqual` answers “not equal”: the difference of their codes is 2.
- **Subnormal numbers.** For 2·dmin and 3·dmin (dmin ≈ 4.9·10⁻³²⁴ is the smallest positive double) the threshold of relative comparison rounds to 0, and it answers “not equal”. `areEqual` answers “equal”: the difference of codes is 1.
- **±0.** Relative comparison treats +0 and −0 as equal, `areEqual` does not, because the signs differ.

Standard functions with default thresholds diverge from it even more. `math.isclose` in Python treats as equal 1.0 and 1.0 + 1e-10, whose difference of codes is 450 360. `numpy.isclose` treats as equal 1e-20 and 2e-20, whose difference of codes is 2⁵²: the second number is twice the first. These tolerances come from external considerations and are built into the functions.

## Speed

Comparison by codes is a check of the signs, one integer subtraction and one integer comparison. Relative comparison and the tolerance via ulp(x) have to compute the threshold from the magnitude of the floating-point numbers at every comparison. Measured on an Intel Core i5-11320H (MSVC, Release x64), a million pairs of numbers. Each method was run 15 times, and the table gives the smallest time:

| Method | ns per comparison | Relative to `areEqual` |
| --- | --- | --- |
| comparison by codes (`areEqual`) | 1.16 | 1.0 |
| relative comparison ε · max(\|a\|, \|b\|) | 6.68 | 5.8 |
| tolerance via `nextafter` | 10.70 | 9.2 |
| tolerance via `ilogb` + `ldexp` | 11.95 | 10.3 |
| tolerance via `frexp` + `ldexp` | 13.25 | 11.4 |

Absolute time depends on the computer, so the ratios matter more.

## Where to look

- [fast-float-compare](https://github.com/yur-spiridonov/fast-float-compare) — a header-only C++ library, tests and a benchmark.
- [Epselon-and-ulp](https://github.com/yur-spiridonov/Epselon-and-ulp) — the detailed discussion: the classical ulp(x) and machine epsilon, the problems they lead to, the definition of ULP<sub>K</sub>, and comparison by codes.

If you run the benchmark on another processor, or find a case where comparison by codes answers differently from what it should, please write to me. I will be glad of criticism.
