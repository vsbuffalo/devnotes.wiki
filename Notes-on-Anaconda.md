I've been [wary of Anaconda](https://twitter.com/vsbuffalo/status/901856178824548352) but recently have employed it to manage an environment shared between my OS X development machine and [bonjovi](https://www.youtube.com/watch?v=dQw4w9WgXcQ), our Coop Lab server. Overall, I think it's good technology as it greatly helps in minimizing time spent on installing software — which gets annoying as a scientist.  

## Tips

1. Don't install Anaconda on OS X for all users -- permissions will be wacky and cause issues.

2. Don't use `conda env export -n your-env` to create `environment.yml` files for creating environments for a project across different operating systems. Conda may install OS-specific dependencies, which hinders portability. Instead hand craft an **minimal environment YAML** file with only top-level project dependencies. Use `conda env export -n your-env > project_depends.yml` for saving the versions of all dependencies for reproducibility reasons, but it's not recommended to reconstruct your environment on a different machine (thanks [Joshua Shapiro](https://twitter.com/jashapiro/status/902259307248582656) and [Jaime Ashander](https://twitter.com/jaimedash/status/902260033127190529) for this advice).

## Channels

Channels are like Homebrew's kegs:

```bash
conda config --add channels r
conda config --add channels bioconda
```

## Building an environment interactively

### Create a new environment

Create a new environment, with python and R:

```bash
conda create -n rpy-base python=3.6.2 r=3.4.1
```

Now, we see this new environment:
```bash
conda env list
# conda environments:
#
default-fwdpy11          /Users/vinceb/anaconda/envs/default-fwdpy11
rpy-base                 /Users/vinceb/anaconda/envs/rpy-base
root                  *  /Users/vinceb/anaconda
```

The store indicates we're currently using the root environment, with your default `$PATH`.

Now, we switch to our new environment:

```bash
source activate rpy-base
(rpy-base)
```

Note the `$PATH` now:

```bash
echo $PATH
/Users/vinceb/anaconda/envs/rpy-base/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin:/Library/TeX/texbin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/opt/X13/bin:/usr/local/texlive/2016basic/bin/x86_64-darwin/:/usr/texbin:/Users/vinceb/anaconda/bin/
(rpy-base)
```

Our anaconda environment is now first in our search `$PATH`.

### Adding Packages

To add new packages, we do:

```bash
conda install install -n rpy-base r-tidyverse
```

This will ask you to proceed. After installation is complete, we see this R package (and its dependencies) are now in the environment:

```bash
conda list
# packages in environment at /Users/vinceb/anaconda/envs/rpy-base:
#
[...]
r-tidyverse               1.1.1                  r3.4.1_0    r
```

### Saving the Conda environment

Now, we can export the environment to a file. **However, this is not recommended for maintaining project environments**. The reason is that the command below returns all dependencies, some of which may be OS X-specific and not portable to Linux servers. A better approach is to maintain a **minimal** list of packages used by your project, and let Conda find the appropriate dependencies. Then, the following can be used to make a manifest of the versions per system (for reproducibility):

```bash
conda env export -n rpy-base > project_depends.yml
```

Ideally, then **hand edit** `project_depends.yml` to the minimal dependencies. We'll call this `rpy-base.yml` — here is a minimal version example:

```bash
name: rpy-base
channels:
- conda-forge
- bioconda
- r
- defaults
dependencies:
- python=3.6.2=0
- r=3.4.1=r3.4.1_0
- r-tidyverse=1.1.1=r3.4.1_0
```

### Loading a Conda environment

This clones a new repo:
```bash
conda env create -n rpy-base2 -f rpy-base.yml
```

which we see with:
```bash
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

Here's how to delete an environment:

```bash
conda env remove rpy-base2
```

Now it's gone:

```bash
conda env list
# conda environments:
#
default-fwdpy11          /Users/vinceb/anaconda/envs/default-fwdpy11
rpy-base              *  /Users/vinceb/anaconda/envs/rpy-base
root                     /Users/vinceb/anaconda
```

### Python notebook hacks

```bash
#!/bin/bash

SERVER=bonjovi  # yes, bonjovi is the name of my server

if [[ "$1" == "client" ]]; then
   echo "setting up ssh forwarding..."
   ssh -N -f -L localhost:8888:localhost:8890 $SERVER || (echo "error: ssh forwarding failed." && exit 1)
   exit
fi

if [[ $# -lt 2 ]]; then
   echo "usage: bash launch_notebook.sh notebook.ipynb [server]"
   exit 1
fi
source activate default-fwdpy11


if [[ "$2" == "server" ]]; then
   jupyter notebook "$1" --no-browser --port=8890
else
   jupyter notebook "$1"
fi
```
