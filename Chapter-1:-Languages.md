### Introduction

Before you dive in to the world of coding, a short term for computer programming, it’s good to learn a little bit about how computers work and what programming really is. This might seem like a bunch of extra information at first, but knowing a little bit about how the computer works inside will help you to understand a lot of things about how programming languages work.

### The CPU

In the center of all the action inside the computer, there’s a piece called the [[CPU|Glossary#CPU]]. CPU stands for "central processing unit"; or just "processor" for short. The CPU is often called the brain of the computer. It has one job, which is to execute instructions that are written by the programmer. What kind of instructions? Well, CPU instructions are usually simple things like adding numbers together, subtracting numbers, or comparing one number to another. CPUs can also temporarily remember numbers, by storing them in a [[register|Glossary#register]], which is just a fancy word for "place to store a number". CPUs usually have a small number of registers, around 10-20; the reason they are important is that most of the other instructions (like adding and comparing) can often only work with numbers that have been temporarily stored in registers.

### Machine Code

CPU instructions are encoded using only ones and zeros, which is called [[machine code|Glossary#machine-code]]. Here’s an example of machine code:
```
        10001011000001100000000000000001
```
This tells the CPU to store the number `1` in register number 0. Number 0? Yep! In computers, things are almost always numbered starting with 0, so register number 0 is the first register.

Machine code is pretty easy to read, right?

:x:

Not if you're human! Writing machine code ain't no way to go through life, son/daughter.

### Assembly Language

In order to make it easier for humans to tell the CPU what to do, [[assembly language|Glossary#assembly-language]] was invented. Assembly language is just another way to write CPU instructions, but it is much easier to understand. All you do is write your instructions in assembly language, give them to another program called an assembler, and the assembler translates your instructions into machine code! The instruction we saw in machine code can be written like this in assembly language:
```
        mov ax, 1
```
This almost makes sense, if you look at it kinda sideways! `mov` means "move a number", `ax` is register number 0 (registers are often given names to make them easier to keep track of), and `1` is the number `1`. Ok!

To do more interesting things, you just give the CPU more instructions. For example, a program to add two numbers together might look like this (you don't need to know what all of this means):

```
        mov ax, [edi]
        mov bx, [edi + 8]
        add ax, bx
        mov [edi], ax
```

It will put two numbers from memory into registers, add them together, then put the answer back into memory. That's not too bad, right?

:x:

Not only is it still kinda weird and hard to understand, but it's also pretty far from being a useful program. There's no code there to do things like ask the person sitting at the computer which numbers they want to add, or tell them what the answer was. Those are kind of important! It turns out that doing things like that is *really hard* in assembly language, and it would take *waaaaay* more instructions. :snail:

Sheesh! Programming sucks, right? If all we had was assembly language, I would have to agree with that statement. Luckily, a lot of other people using assembly language thought that very same thing, and they came up with something better (a lot of better things, in fact).

### High-Level Languages

Instead of having to tell the CPU exactly what to do, wouldn't it be nice if you could just describe what you want to do in more readable way, and let the computer figure it out? Of course! A good analogy for programming is giving directions to another person. Which of these is easier to say (correctly)? Or easier to follow?

> Go forward 2 meters. Turn 90 degrees clockwise. Go forward 5 meters. Turn 25 degrees counterclockwise. Extend your arm. Grasp the cylinder. Move the cylinder directly above you. Invert the cylinder.

or

> Go get that glass of water and dump it on your head.

That is the difference between assembly language and [[high-level languages|Glossary#high-level-language]]. A high-level language is a layer between you and the CPU. This way, you don't have to describe exactly what has to happen inside the computer; you just describe what you want to see it do. The program we looked at above, to add two numbers, might look like this in a high-level language:

```
        ans = a + b
```

Simple! In fact, if we wanted to make it do that other stuff we talked about&mdash;like asking the person sitting at the computer for two numbers, and telling them the answer&mdash;we only need to add 3 more lines (you don't need to know what all this means):

```
        a = int(input('Type the first number: '))
        b = int(input('Type the second number: '))
        ans = a + b
        print('The answer is ' + str(ans))
```

Now we can really do some programming! High-level languages are where it's at. :+1:

There are hundreds of different high-level languages, and they offer all sorts of different features that you can explore once you've learned the basics. There is one distinction that's important, though, and that is the distinction between compiled and interpreted languages.

### Compiled or Interpreted?

[[Compiled languages|Glossary#compiled-language]] are a little bit like assembly language. You write your program first and then give it to another program (called a compiler) which turns it into machine code. You can then run your program on any computer that understands those instructions. Compiled programs run very fast, because they are already in machine code. The processor simply has to read the instructions and execute them in order! Some examples of compiled languages are C/C++, and Java.

[[Interpreted languages|Glossary#interpreted-language]] are a bit different. You still write your program first, but instead of compiling it you just hang on to it. You give it to another program (called an interpreter) *each time you want to run it*, and the interpreter runs your program. Interpreted languages usually run a bit slower, since the interpreter is reading the program each time it runs. You also need two things to run your program: the program, and the interpreter. The cool part about interpreted languages is that you can also interact with the interpreter, which makes it easy to test things out and learn new things. Some examples of interpreted languages are JavaScript/TypeScript, Perl, and Python.

### Conclusion

Phew! That's a lot of information, but it's really good to know the basics before jumping in. You can always come back to this section to refresh your memory if you see a word you remember learning but can't remember what it meant.

In [[Chapter 2: Python]], we're going to get right down to it and start learning a high-level, interpreted language.