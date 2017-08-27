**Note: these notes are deprecated, as the iPython notebook → Jupyter notebook**

See the Jupyter [devwiki page](https://github.com/vsbuffalo/devnotes/wiki/Jupyter-Notebooks).

First, many important hacks have been incorporated in my ipython default profile configuration, available in my [dotfiles repository](https://github.com/vsbuffalo/dotfiles/tree/master/ipython-profile-default).

## Get a qtconsole from iPython notebook

Even with a notebook, sometimes you need scratch paper:

    %qtconsole

opens up a ipython qtconsole running the same kernel.

## Enable higher resolution matplotlib for Retina displays

Change the configuration: 

    %config InlineBackend.figure_format='retina' 

or add this to your [ipython configuration](https://github.com/vsbuffalo/dotfiles/blob/master/ipython-profile-default/ipython_config.py#L14).

## Slots and xreload

There appears to be an issue with classes that use `__slots__` and `xreload`, which I believe is used by iPython. Here's [a quick note here](http://posted-stuff.blogspot.com/2010/09/roguelike-mud-progress-4.html). My error:

    *** TypeError: descriptor 'segments' for 'Individual' objects doesn't apply to 'Individual' objec

Commenting out `__slots__` solves this issue, but is rather annoying. See also http://svn.python.org/projects/sandbox/trunk/xreload/xreload.py