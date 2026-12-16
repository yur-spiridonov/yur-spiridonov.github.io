---
layout: home
list_title: "Posts"
---

Hello. My name is Iouri Spiridonov. I am an engineer and independent researcher from Canada, Newmarket (Ontario). For most of my life I worked on digital hardware, and now I think about how a computer calculates with fractional numbers.

The IEEE 754 standard has been in use for forty years, and it works well. But the more closely I read it, the more questions I have. Above all: why is computer arithmetic so different from the ordinary arithmetic of finite approximate numbers? Why is normalization needed? Where do subnormal numbers and a signed zero come from, when ordinary arithmetic has neither? Why can't you tell from a result how many of its digits are correct? I collected my questions in the post [Binary arithmetic for decimal computations: problems](/2026/05/12/binary-arithmetic-problems/).

After some thought I arrived at the **NPAT** concept: treat a floating-point number simply as an integer with a scale. Then much of what complicates IEEE 754 simply does not arise. The first practical test of this idea is the NPAt SKq addition algorithm: on an integer ALU alone it gives the same result as the standard, bit for bit.

Here I share my thoughts as the work goes on. These are not papers or documentation, but rather a working diary: hypotheses, observations, sometimes mistakes. If you see that I am wrong about something, please say so in the comments under the post. A debate interests me more than agreement.

Formal materials are on GitHub: [the NPAT concept](https://github.com/yur-spiridonov/NPAt-Core-Research) · [the NPAt SKq algorithm](https://github.com/yur-spiridonov/NPAt-SKq-addition) · [fast-float-compare](https://github.com/yur-spiridonov/fast-float-compare)
