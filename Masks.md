You are able to compare your strings with custom masks.
For example, here is the mask: "H*??l*".
What does this mean?

First of all, we need to investigate characters (tools) of this mask.<br />
1) \* - any length substring, even empty. <br />
2) ? - any substring with length equal to one, not empty. <br />

That's all. So, with `"?????"` we can say, that any word with 5 characters corresponds to this mask.<br />
`"*"`, `"*****"`, `"**********"` - This masks same. <br />And absolutely any word corresponds to them.

And you can use in **Swift** like this:

`"Hello".corresponds(to: "*?????*") // true`

`"Hello".corresponds(to: "Hell?") // true`

`"Hello".corresponds(to: "Zell?") // false`

`"Hello".corresponds(to: "*ell?") // true`