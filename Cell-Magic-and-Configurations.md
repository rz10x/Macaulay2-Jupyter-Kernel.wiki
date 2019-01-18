M2JK implements a minimal version of the so-called "cell magic" from IPython.
Cell magic is a comment statement that interacts with the Jupiter kernel rather than with Macaulay2.
It allows for changing configurable options on the fly.
For example, you can change the way Macaulay2's output is presented by switching the [[output mode]],
or to set specific timeouts for a cell calculation.

To set an configure option `key` to `value`, add the line
```
-- % key = some value 
```
Whitespaces are mostly irrelevant.
