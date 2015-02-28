By default, Python handles `SIGPIPE` in a non-standard way. There's more on this issue [here](http://www.chiark.greenend.org.uk/ucgi/~cjwatson/blosxom/2009-07-02-python-sigpipe.html) and it has caused problems between [Samtools and Tophat](https://www.biostars.org/p/112749/#117749).

It can be solved with this fix from Colin Watson:

    import signal
    import subprocess

    def subprocess_setup():
        # Python installs a SIGPIPE handler by default. This is usually not what
        # non-Python subprocesses expect.
        signal.signal(signal.SIGPIPE, signal.SIG_DFL)

    subprocess.Popen(command, preexec_fn=subprocess_setup)