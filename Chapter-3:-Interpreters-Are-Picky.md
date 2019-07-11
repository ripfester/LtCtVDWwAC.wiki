### Introduction

If you've been typing good math expressions so far, congratulations! The interpreter probably seems pretty accommodating. If you have typed anything wrong, though, you may have seen the dark side of the interpreter. Yes, all interpreters at some point in their lives listen to industrial music and put on black lipstick. Sometimes the angst of years gone by comes out, and the interpreter spews lots of stuff that is definitely *not* what you were expecting. ~~Welcome to the teenage years.~~

### Invalid Syntax

If you've already typed a bad statement, you may have seen something about invalid syntax. If not, go ahead and type something bad now:

```
I: 5+
  File "<ipython-input-15-7fd34a819fa2>", line 1
    5+
      ^
SyntaxError: invalid syntax
```

Whoa! That's a lot of stuff! You can ignore the `File...` part for now, but let's look at the `SyntaxError`. [[Syntax|Glossary#syntax]] is the word for how you write your statements. Invalid syntax basically means that you wrote something the interpreter didn't understand. Sort of like if your friend came up to you and said "Balance banana create and!" It's not good syntax, so instead of trying to guess what you meant the interpreter will just tell you it can't deal with it. Also, you might notice that there's no `O:` in the output; that's because when the interpreter doesn't understand your statement, you don't get a result. It does try to help you out though&mdash;see that little caret (`^`)? That is pointing to the spot in your statement that didn't make sense. Often, it will help you figure out what's wrong. In this case, I didn't say what should be added to `5`. That's easy to fix. Try pressing the up arrow to bring back your last statement (up and down arrows let you search through statements you've already typed, and re-use them). Let's add a number to the end:

```
I: 5+5
O: 10
```

Cool. Now it makes sense again!

### Continuation

Another thing you might see that could be confusing is a "continuation prompt". Try typing `5+(`:

```
In [1]: 5+(
   ...:
```

Here the interpreter is telling you, "Hey buddy! You didn't finish your statement!" This is a little different from a syntax error, and can happen if you type a special kind of statement that is allowed to take up more than one line. In this case, it's because there's an open parenthesis but no close parenthesis. Usually the interpreter expects you to finish your statement on one line, but if your statement has things inside of parentheses you are allowed to put a new line inside of them (there are other cases too, but for now we'll just talk about parentheses).

So! Our statement isn't finished, and what we type next will determine how the interpreter responds. If we type `)`, then the interpreter will know our statement is finished but we'll get a syntax error since `5+()` still doesn't make sense. On the other hand, if we type `5)` then we've actually made a valid math expression: `5+(5)`, and we know what the answer should be:

```
In [1]: 5+(
   ...: 5)
Out[1]: 10
```

All better!

###