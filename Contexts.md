Values in a context are always associated with a namespace, so you _must_ specify it:

    print ctx.paths.input
    if ctx.build.debug: ...
    ctx.myproject.myvalue = 'hello'

They are also always attached to the current thread. (You will probably never need multithreading
in your build scripts, but keep it in mind.)

You can always access the currently attached context by using `current_context()`:

    with current_context() as ctx:

When you do this, the `ctx` is treated as _immutable_ by default: if you try to change its values,
you will get an exception. The reason for this is to avoid bugs: changing values somewhere else in
your code can lead to unexpected behavior.

Contexts are _nested_ by default. So, if you create a new context, it will inherit all values from
the parent context, allowing you to override them but _not_ change them:

    def myfunc():
        with new_context() as ctx:
            print 'myfunc:', ctx.myproiect.a
            ctx.myproiect.a = 'hello2'
            ctx.myproiect.b = 'hello3'

    with new_context() as ctx:
        ctx.myproiect.a = 'hello1'
        myfunc()
        print ctx.myproiect.a
        print ctx.get('myproiect.a')

This will output:

    myfunc: hello1
    hello1
    None

Again, the reason for this is to avoid bugs: you don't want other parts of your code to mangle your
configuration.

The default behavior can be changed: do so only if you know what you're doing.
