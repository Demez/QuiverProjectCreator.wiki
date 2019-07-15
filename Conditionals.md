### Basics
Conditionals are stored as numbers, and are checked for whether to use a block or not, like an if statement

***

Creating a conditional:
```
$Conditional Example 1
```

***

Conditionals can be used as a simple true or false check

Any positive number is True, and 0 is False

This would return True and the block would be used:
```
Key Value [$EXAMPLE]
```

***

You don't need to define a conditional to use one either, just put in any number you want:
```
Key Value [100]
```

***

### Comparing Conditionals

Conditionals can be compared in many ways, and you can use as many as you want

Or Check:
```[$FOO || $BAR]```

And Check
```[$FOO && $BAR]```

You can also use them in parenthesis:
```
[($FOO || $BAR) && $POSIX]
```

You can also compare the values of conditionals with these operators:
```
>=  >  =  <  <=
```