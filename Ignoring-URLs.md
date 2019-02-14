By default, Transformer converts all requests found in the HAR files you provide.
However, you can “**blacklist**” (i.e. ignore) certain URLs by creating a `.urlignore` file in the directory
in which Transformer is called.

# Example

A `.urlignore` containing:
```
google
www.facebook.com
https://mosaic
```

... would ignore requests with URLs such as `https://www.google.com`, `https://www.facebook.com/`, and
`https://mosaic01-abc.js` (amongst others).

We provide an example blacklist file called [`.urlignore_example`](https://github.com/zalando-incubator/Transformer/blob/master/transformer/.urlignore_example) that you can use as a base.
Note that you will need to rename it for Transformer to take it into account.