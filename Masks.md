You are able to compare your strings with custom masks.
For example, here is the mask: "H*??l*".
What does this mean?

First of all, we need to investigate characters (tools) of this mask.
1) \* - any length substring, even empty.
2) ? - any substring with length equal to one, not empty.

That's all. So, with `"?????"` we can say, that any word with 5 characters corresponds to this mask.
`"*"`, `"*****"`, `"**********"` - This masks same. And absolutely any word corresponds to them.

And you can use in **Swift** like this:
`"Hello"`.corresponds(to: "*?????*") // true`\n
`"Hello"`.corresponds(to: "Hell?") // true`\n
`"Hello"`.corresponds(to: "Zell?") // false`\n
`"Hello"`.corresponds(to: "*ell?") // true`\n