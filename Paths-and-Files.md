The context stores the essentials. Here are complete paths:

    ctx.paths.root # defaults to location of build script
    ctx.paths.input # defaults to paths.root
    ctx.paths.output # defaults to paths.root/build

Here are paths relative to `paths.output`:

    ctx.paths.binary_relative
    ctx.paths.object_relative

You can build you own paths based on these:

    join_path(ctx.paths.root, 'deploy', project.variant, 'debug' if ctx.build.debug else 'release') 

(There is a lazy version of this, `join_path_later`. See [Out-of-Order Execution](Out-of-Order-Execution) for more details.) 

Most of your work will be about gathering input files, since the executors will by default use the
output paths in the context. The most important utility for gathering files is glob, which returns
a list:

    inputs = glob('src/**/*.cpp')

If you can't get what you need exactly from a single `glob()` call, you can use standard Python
code to manipulate the list, including combining severals globs together. You can also set `path=`
to change the base path of `glob()` to something other than the input path. Or, to specify an
individual path:

    input_path('resources/logo.png')

Executable Paths
----------------

Rōnin insists on using _full paths_ to all executables, whether they are specified in the Ninja file
or when it calls external tools. (It's sad how many build systems break this very basic security
principle.) You should do it, too! Rōnin can help by providing you with a
`which()` function:

    rsync_command = which('rsync')

For even more security, you can add your own code to make sure that `which()` returns a permissible result. Checking the directory prefix (is it in a system dir, like `/usr/bin/`?) may be good enough.