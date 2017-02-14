You might want your build script to also install the built output, as well as other
resources.

To do this, you just need a phase with the ``Copy`` executor. If you have other special
operations to run other than just copying, you may consider adding a run
(see [running](Testing and Running) for more information).

A special `--install` CLI argument can be used to turn on an install flag. It is merely a convenience: you do not have to pay any attention to it and can use Copy in any build. Here's an example of using it:

    install_path = ctx.get('paths.install', join_path(ctx.paths.root, 'install'))
    
    if ctx.build.install:
        Phase(project=project,
              name='install',
              executor=Copy(),
              inputs_from=['build'],
              output_strip_prefix_from='build',
              output_path=install_path)

You would run it like so:

    ./build.py --install --set paths.install=/usr/bin

See the [installing example](/tliron/ronin/tree/master/examples/installing) for more details.
