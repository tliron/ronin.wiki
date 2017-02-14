You can have your build script install the built output, as well as other
resources.

To do this, you just need a phase with the ``Copy`` executor.

A special `--install` CLI argument can be used to turn on an install flag. It is merely a convenience: you do not have to pay any attention to it and can use Copy in any build. Here's an example of using it:

    if ctx.build.install:
        Phase(project=project,
              name='install',
              executor=Copy(),
              inputs_from=['build'],
              output_strip_prefix_from='build',
              output_path=ctx.paths.install)

Note the use of ``output_strip_prefix_from=`` which makes sure we remove the output path. Without it, the Copy
would still work but would add extra directories, which we might not want.

You would run it like so:

    ./build.py --install --set paths.install=/usr/bin

See the [installing example](/tliron/ronin/tree/master/examples/installing) for more details.

If you have other special operations to run other than just copying, you may consider adding a run
(see [running](Testing and Running) for more information). For example:

    if ctx.build.install:
        project.run[2] = ['update-desktop', 'arg1', 'arg2']
