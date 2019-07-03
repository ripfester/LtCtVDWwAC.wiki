### Introduction

Python is an [[interpreted|Glossary#interpreted-language]] [[high-level|Glossary#high-level-language]] language. This makes it a great language to learn with, because it's easy to do complicated things and because you can interact with the interpreter. In fact, in the beginning that's all we'll do: talk to the interpreter and ask it questions, to get a feel for how programming works. But first, we have to install Python.

### Installing Python

I've been calling Python a language (because it is), but "python" is also the name of the Python interpreter, which is a program you can run just like Chrome or Minecraft. In order to run your own programs, you have to have the interpreter. We're going to use a program called **Mu** (pronounced like the sound a kitten makes), which you should now get from [the Mu download page](https://codewith.mu/en/download). It's ok, I'll wait. 😸

### The REPL



### The CPU

In the center of all the action inside the computer, there’s a piece called the **CPU**. CPU stands for "central processing unit"; or just "processor" for short. The CPU is often called the brain of the computer. It has one job, which is to execute instructions that are written by the programmer. What kind of instructions? Well, CPU instructions are usually simple things like adding numbers together, subtracting numbers, or comparing one number to another. CPUs can also temporarily remember numbers, by storing them in a **register**, which is just a fancy word for "place to store a number". CPUs usually have a small number of registers, around 10-20; the reason they are important is that most of the other instructions (like adding and comparing) can often only work with numbers that have been temporarily stored in registers.

### Machine Code

CPU instructions are encoded using only ones and zeros, which is called **machine code**. Here’s an example of machine code:
```
        10001011000001100000000000000001
```
This tells the CPU to store the number `1` in register number 0. Number 0? Yep! In computers, things are almost always numbered starting with 0, so register number 0 is the first register.

Machine code is pretty easy to read, right?

:x:

Not if you're human! Writing machine code ain't no way to go through life, son/daughter.

### Assembly Language

In order to make it easier for humans to tell the CPU what to do, **assembly language** was invented. Assembly language is just another way to write CPU instructions, but it is much easier to understand. All you do is write your instructions in assembly language, give them to another program called an assembler, and the assembler translates your instructions into machine code! The instruction we saw in machine code can be written like this in assembly language:
```
        mov ax, 1
```