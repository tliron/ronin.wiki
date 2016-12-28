The context stores the essentials. Here are complete paths:

    ctx.paths.root # defaults to location of build script
    ctx.paths.input # defaults to {root}
    ctx.paths.output # defaults to {root}/build

Here are paths relative to {output}:

    ctx.paths.binary_relative
    ctx.paths.object_relative

You can build you own paths based on these:

    join_path(ctx.paths.root, 'deploy', project.variant, 'debug' if ctx.build.debug else 'release') 

(There is a lazy version of this, `join_path_later`. See [Out-of-Order Execution](Out-of-Order Execution) for more details.) 

Most of your work will be about gathering input files, since the executors will by default use the
output paths in the context. The most important utility for gathering files is glob, which returns
a list:

    inputs = glob('src/**/*.cpp')

If you can't get what you need exactly from a single `glob()` call, you can use standard Python
code to manipulate the list, including combining severals globs together. You can also set `path=`
to change the base path of `glob()` to something other than the input path. Or, to specify an
individual path:

    input_path('resources/logo.png')
