To install the development snapshot of Rōnin (until we have proper releases):

    sudo apt install python-setuptools
    sudo -H easy_install pip
    sudo -H pip2 install git+https://github.com/tliron/ronin.git

Since Ninja is just one small self-contained executable, it's easy to get it by downloading the
[latest release](https://github.com/ninja-build/ninja/releases). Just make sure it's in your
execution path, or run Rōnin with `--set ninja.command=` and give it the full path to `ninja`.
Older versions (they work fine) are also available on Debian/Ubuntu:

    sudo apt install ninja-build 

For your `build.py` build script, copy from one of the [examples](https://github.com/tliron/ronin/tree/master/examples) to start.