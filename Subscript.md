That's very easy to use methods.

For example, you have this String:

"**ABCDE**" - 5 first symbols of alphabet.

You can access any of them by subscript this string.

```
let string = "ABCDE"
string[0] // A
string[1] // B
string[2] // C
string[3] // D
string[4] // E
```

But if you'll go out of bounds this array, you will receive crash. For this case, i created optional subscript.
```
let string = "ABCDE"
string[4] // Optional("E")
string[5] // nil
```