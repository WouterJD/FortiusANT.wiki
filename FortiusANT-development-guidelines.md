When developing FortiusANT, the following guidelines were followed.
If code is proposed through PR's it would be nice to maintain these same guidelines.

## Editor

- Convert tabs to spaces
- One tab = 4-spaces

It depends what editor you use how this is set.

In Visual Studio Code:
- File, Preferences, Settings
- tab Workspace
- search for tabSize
- Detect indentation = true
- tabSize = 4



## Comment

Comment serves to explain **what and why**, where the code itself details the **how**.

Separating comment from the code, makes it possible to read either the comment (what is happening and why) or the code itself (how is it implemented).

The currently available code serves as an example about the intention.

## Code complexity

Even though following code may be perfectly correct,
without comment and because of multiple nesting it's difficult to understand.

At first, comment is required to explain the what/why of the code (see above).

Also, since the purpose of the code is not explained, it is impossible to detect an error without reverse engineering the code and the context.

    def f(val,bits):
        if val>>(bits-1) == 1: 
            return 0-(val^(2**bits-1))-1 
        else:
            return val

    value = f((data[39]<<8)|data[38],16)

And if constructs are repeatably used, make a function to encapsulate complexity.

    value1 = f((data[39]<<8)|data[38],16)
    value2 = f((data[13]<<8)|data[14],16)
    value3 = f((data[11]<<8)|data[10],16)

this kind of code makes it difficult to find the error as present in the previous example.

## Do not use constants in code
Instead of:

    array[1]

The code should be

    sunday=1 
    array[sunday]

Because `array[sunday]` is not the same as `array[1]` (in the eye of the reader):
