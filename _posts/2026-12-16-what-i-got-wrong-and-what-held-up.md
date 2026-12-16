---
layout: post
title: "What I got wrong — and what held up"
date: 2026-12-16
author: Iouri Spiridonov
tags: [NPAt, IEEE754, floating-point]
---

In May I wrote here that my addition algorithm was 1.46–2.26 times faster than the hardware FPU. That was too strong a claim, and I want to tell how this came to light.

### Where "faster than the FPU" came from

I got those numbers on a test where the same number was added to the accumulator again and again: x1 + x2 + x2 + … In that case the aligned addend can be computed once, and after that only integers are added — and then the integer algorithm really does outpace the FPU. I rechecked: in this special case the speed-up of 1.55–2.68 times (2.42 times with a subnormal addend) holds.

The mistake was that I presented a special case as the general one. When both addends change, the hardware FPU is about four times faster than my algorithm. And that is natural: the hardware does in one instruction what a program does in dozens.

### What to compare with, honestly

A software algorithm should be compared with another software algorithm — with what runs on processors without an FPU. I took Berkeley SoftFloat, a well-known software implementation of IEEE 754, as the baseline. The result on the same computer:

- the new version of my algorithm, NPAt SKq, is about 1.6 times faster than SoftFloat;
- by operation count on a simple processor, NPAt SKq needs 31% fewer cycles than SoftFloat.

So in the general case my algorithm does not compete with the hardware FPU, but it does outpace the software implementation of the standard. That is more modest than "faster than the hardware", but it is true. And for processors without an FPU, this is exactly the comparison that makes sense.

### What else I revisited

- **Normalization.** I wrote that my algorithm has none. The NPAT concept indeed has none. But SKq must give a result bit-exact with IEEE 754, so after an addition it brings the result to the form the standard requires.
- **Verification.** Earlier I checked agreement to 50 decimal places of the final sum. Now every addition is compared with the FPU bit by bit: millions of random pairs, long chains, comparison with float at t = 24. No discrepancies.
- **The q flag.** In the post on comparing numbers I described q as a flag that a number carries with it. In the current algorithm it is a working bit of a single addition. I will come back to this topic.

### What held up

- The result is bit-exact with IEEE 754 double — on an integer ALU alone.
- The sign lives inside the number, in two's complement, and there is no need to compare magnitudes.
- Subnormal numbers go through the same code as all the others.
- Precision is the parameter t: one code computes with any t. In NPAt SKq t is set from 4 to 53 bits, and t = 24 (float) and t = 53 (double) are verified bit-exact with the hardware FPU. Theory implies that t = 4 and t = 256 do not differ in principle: t can be any integer that fits in one or several registers.

The idea has stayed the same: a floating-point number is an integer with a scale, and it can be handled more simply. What changed is my estimate of what this gives in practice.

Code, benchmarks and description are in [NPAt-SKq-addition](https://github.com/yur-spiridonov/NPAt-SKq-addition). If you manage to run them on another processor, please write and tell me what you got. I am very interested.
