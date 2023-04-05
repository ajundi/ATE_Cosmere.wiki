# This Wiki
This wiki is meant to server as a documentation of this journey and what I learnt. It will contain many of the finer details and findings as I expand the code base. I have already learnt a lot from my C# implementation and I will be sharing the details that are not restricted by my employer. 

# ATE Cosmere
The ATE Cosmere is a mature C# project that I architected and implemented as part of my career over the past couple of years (not publicly available for now unfortunately). However, this repository is a '[Rustification](https://www.technologyreview.com/2023/02/14/1067869/rust-worlds-fastest-growing-programming-language/)' of that project and in a way a fresh cleaner start. As I worked more and more with C# (and loved it) I couldn't help but miss the native support for Option and Result types. Moreover, C# performance did leave a bit to be desired especially when I started analyzing huge amount of data in memory. Moreover, I didn't really like the idea of a runtime that needs to be installed before my binaries could run using the latest .NET release. Even with the options of embedding the runtime, it felt quite bloated. 

## Naming origin
The name ATE Cosmere is composed of two parts. ATE is an abbreviation for Automated Test(ing) Equipment. On the other hand "Cosmere" is inspired by one of my favorite authors. In this context it refers to the way this architecture is built with separate modules slowly coming together into a higher level epic. More details on that as the code base is built.

## Philosophy
One of the most important concepts I learnt from programming veterans are the main ingredients of scalable software. To have a software that can be easily scaled, is to have a scale-free architecture. To have scale-free architecture one must satisfy at least two criteria:
1. The level of complexity should remain the same at every level of abstraction. Meaning complexity shouldn't increase nor decrease as we move up or down between the abstraction layers. In simple words, every function should feel similar in complexity as any other more or less.
2. The complexity shouldn't exceed what can fit in the average programmer's conscious attention. (I know this is subjective and hard to quantify but it is a general rule of thumb. If you felt that you are losing track then that's an indication that you need to introduce a layer of abstraction or refactor a method or two out with a good meaningful name).

## Programming Veterans
A lot of the work is inspired by veterans such as [Kevlin Henny](https://en.wikipedia.org/wiki/Kevlin_Henney), [Dave Farley](https://uk.linkedin.com/in/dave-farley-a67927), [Scott Wlaschin](https://scottwlaschin.com/) and many more (to be added).
If I deviate from best practices recommended by these individuals then it is mostly due to my own love for experimentation and learning some thing from my experiences.  
  
 
