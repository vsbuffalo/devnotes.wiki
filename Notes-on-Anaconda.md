
## Tips

1. Don't install Anaconda on OS X for all users -- permissions will be wacky and cause issues.

## Channels

Channels are like Homebrew's kegs:

```bash
conda config --add channels r
conda config --add channels bioconda
```

## Building an environment interactively

### Create a new environment

Create a new environment, with python and R:

```
conda create -n rpy-base python=3.6.2 r=3.4.1
```

Now, we see this new environment:
```
conda env list
# conda environments:
#
default-fwdpy11          /Users/vinceb/anaconda/envs/default-fwdpy11
rpy-base                 /Users/vinceb/anaconda/envs/rpy-base
root                  *  /Users/vinceb/anaconda
```

The store indicates we're currently using the root environment, with your default `$PATH`.

Now, we switch to our new environment:

```
source activate rpy-base
(rpy-base)
```

Note the `$PATH` now:

```
echo $PATH
/Users/vinceb/anaconda/envs/rpy-base/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin:/Library/TeX/texbin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/opt/X13/bin:/usr/local/texlive/2016basic/bin/x86_64-darwin/:/usr/texbin:/Users/vinceb/anaconda/bin/
(rpy-base)
```

Our anaconda environment is now first in our search `$PATH`.

### Adding Packages

To add new packages, we do:

```
conda install install -n rpy-base r-tidyverse
```

This will ask you to proceed. After installation is complete, we see this R package (and its dependencies) are now in the environment:

```
conda list
# packages in environment at /Users/vinceb/anaconda/envs/rpy-base:
#
[...]
r-tidyverse               1.1.1                  r3.4.1_0    r
```

### Saving the Conda environment:

Now, we can export the environment to a file:

```
conda env export -n rpy-base
```

which we can redirect to `> rpy-base.yml`.


### Loading a Conda environment

This clones a new repo:
```
conda env create -n rpy-base2 -f rpy-base.yml
```

which we see with:
```
$ conda env list
# conda environments:
#
default-fwdpy11          /Users/vinceb/anaconda/envs/default-fwdpy11
rpy-base              *  /Users/vinceb/anaconda/envs/rpy-base
rpy-base2                /Users/vinceb/anaconda/envs/rpy-base2
root                     /Users/vinceb/anaconda
```

which we can now use `source activate rpy-base2` to use.

### Removing an environment

```
conda env remove rpy-base2
```

Now it's gone:

```
conda env list
# conda environments:
#
default-fwdpy11          /Users/vinceb/anaconda/envs/default-fwdpy11
rpy-base              *  /Users/vinceb/anaconda/envs/rpy-base
root                     /Users/vinceb/anaconda
```
