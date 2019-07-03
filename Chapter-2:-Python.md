### Introduction

Python is an [[interpreted|Glossary#interpreted-language]] [[high-level language|Glossary#high-level-language]]. This makes it a great language to learn with, because it's easy to do complicated things and because you can interact with the interpreter. In fact, in the beginning that's all we'll do: talk to the interpreter and ask it questions, to get a feel for how programming works. But first, we have to install Python.

### Installing Python

I've been calling Python a language (because it is), but "python" is also the name of the Python interpreter, which is a program you can run just like Chrome or Minecraft. In order to run your own programs, you have to have the interpreter. We're going to use a program called **Mu** (pronounced like the sound a kitten makes), which you should now get from [the Mu download page](https://codewith.mu/en/download). It's ok, I'll wait. 😸 When you run Mu, it will ask you what kind of project you want. Select **Python 3**, and you'll find yourself at an empty window that says "Write you code here :-)". We'll do that soon, but first I want to introduce you to something called the [[REPL|Glossary#REPL]].

### The REPL

[[REPL|Glossary#REPL]] (pronounced like "repple") stands for "Read-Eval-Print Loop", and it's a special mode that the most interpreters have that lets you experiment in the language without actually writing a program. Think of it as a conversation with the interpreter: it waits patiently for you to type something for it to *Read*, which it them *Eval*uates (processes). After your statement is evaluated, the interpreter will *Print* the result and begin waiting again--making a *Loop*.

Go ahead and click on REPL at the top of the Mu window (it has a keyboard icon), and at the bottom you will see the interpreter fire up. It will print some information like the Python version, date that the interpreter was built, and more. The part we are interested in right now is where it says `In [1]:` with a blinking cursor. The interpreter is listening... let's type our first Python [[statement|Glossary#statement]]! Go ahead and type your favorite number in at the prompt, and hit Enter (this tells the interpreter that you're done typing), and see what happens. My favorite number is 7, so here goes:

```
In [1]: 7
Out[1]: 7
```

**HOW AMAZING IS THAT?!** I mean, you typed a number, and with the *massive computing power* at your fingertips, the computer **amazingly** printed your number right back at you! 🤣 Ok, maybe it's not that amazing... but what happened?

### Statements

A [[statement|Glossary#statement]] is a single chunk of instruction that makes the language do something. If that sounds vague, it's because it kind of is: statements are the basic unit of the language (like a sentence in English). Believe it or not, `7` is a statement in Python! It doesn't *really* do anything, but it *does* have a [[result|Glossary#result]]. Actually, in Python all statements have a result. After you type a statement into the REPL and the interpreter processes it, what it prints out is its result. So, not only is `7` a statement, but we know what its result is too! It's... uh... `7`. 🙄 Ok, maybe that's pretty obvious.