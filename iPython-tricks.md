First, many important hacks have been incorporated in my ipython default profile configuration, available in my [dotfiles repository](https://github.com/vsbuffalo/dotfiles/tree/master/ipython-profile-default).

## Get a qtconsole from iPython notebook

Even with a notebook, sometimes you need scratch paper:

    %qtconsole

opens up a ipython qtconsole running the same kernel.

## Enable higher resolution matplotlib for Retina displays

Change the configuration: 

    %config InlineBackend.figure_format='retina' 

or add this to your [ipython configuration](https://github.com/vsbuffalo/dotfiles/blob/master/ipython-profile-default/ipython_config.py#L14).

