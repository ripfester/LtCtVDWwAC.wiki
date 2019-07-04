### Introduction

If you've been typing good math expressions so far, congratulations! The interpreter probably seems like a fairly willing participant. If you have typed anything wrong, though, you may have seen the dark side of the interpreter. Yes, all interpreters at some point in their lives listen to industrial music and put on black lipstick. Sometimes the angst of years gone by comes out, and the interpreter spews lots of stuff that is definitely *not* what you were expecting. ~~Welcome to the teenage years.~~

### Invalid Syntax, Continuation, and Whitespace

If you've been typing good math expressions this whole time, congratulations! If so, go ahead and try a bad one:

```
I: 5+
  File "<ipython-input-15-7fd34a819fa2>", line 1
    5+
      ^
SyntaxError: invalid syntax
```

Whoa! That's a lot of letters! You can ignore the `File...` part for now, but let's look at the `SyntaxError`. [[Syntax|Glossary#syntax]] is the word for how you write your statements. Invalid syntax basically means that you wrote something the interpreter didn't understand. Sort of like if your friend came up to you and said "Balance banana create and!" It's not good syntax, so instead of trying to guess the interpreter will just tell you it can't deal with it. It does try to help you out though--see that little caret (`^`)? That is pointing to the spot in your statement that didn't make sense. Often, that will help you figure out what's wrong. In this case, I didn't say what should be added to `5`. That's easy to fix. Try pressing the up arrow--up and down arrows let you re-use statements you've already typed. Let's add a real number:

```
I: 5+5
O: 10
```

Cool. Now it makes sense again! One more thing you might see that could be confusing is a "continuation prompt". Try typing `5+(`:

```
In [1]: 5+(
   ...:
```

Here the interpreter is telling you, "Hey buddy! You didn't finish your expression!" There's an open parenthesis but no close parenthesis. What we type next will determine how the interpreter responds. If we type `)` we'll get a syntax error since `5+()` still doesn't make sense. On the other hand, if we type `5)` then that will turn into 