In this tutorial, you'll learn about another feature in r++, which is variadic functions.

## Variadic functions
While the name might sound scary, variadic functions are a very simple concept. They are essentially normal functions with a signature, which has a special meaning. This signature allows them to accept any amount of values convertible to a certain type. For example when we use `util:ArrayInt`, we can pass any amount of values convertible to `int` and it literally returns them back as an `array int`. This function looks like this:
```javascript
/* from base.r */
function->array int util:ArrayInt(array int aValues)

    return aValues;
end
```

todo...