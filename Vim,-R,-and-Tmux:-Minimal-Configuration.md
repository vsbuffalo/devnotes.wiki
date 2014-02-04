## Motivation

I switched to Vim recently after using Emacs for 6 years, mostly because Emacs chording was starting to take a toll on my arms (I've had bouts of RSI). Vim's modal approach to editing is much easier on my fingers and arms (and even after years in Emacs, I was surprised how fast Vim editing is). I have a massive [~/.emacs.d](https://github.com/vsbuffalo/.emacs.d) file with customizations that greatly improve my productivity, so I'm in the process of porting the relevant ones to Vim. Since I code frequently in R, I needed a way to send scripts to an R process.

Emacs uses [ESS](http://ess.r-project.org/) (Emacs Speaks Statistics) for this — an inferior R process runs inside of Emacs, and key bindings provide a way to send lines of a script off for evaluation. This fits how Emacs was designed — it's big and full of features like `M-x shell` and an [entire shell implementation written in lisp](http://www.gnu.org/software/emacs/manual/html_mono/eshell.html). Vim's approach is much different, and it's used more frequently alongside a standalone shell. However, having an easy way to send arbitrary lines of code from a script in Vim to some process is useful, so the Vim community seems to have adopted tmux, a terminal multiplexer for this task (I see this approach coming from the Ruby community, so thanks!). Vim + tmux creates are really nice lightweight framework to roll your own IDEs (the plugin [tslime](https://github.com/kikijump/tslime.vim) implements this generally, and is similar to an older version implemented around GNU Screen called [slime.vim](http://technotales.wordpress.com/2007/10/03/like-slime-for-vim/)). 

There's an existing Vim plugin to communicate with R — [Vim-R-plugin](https://github.com/vim-scripts/Vim-R-plugin), but I didn't like its configuration script, which added line to my `~/.vimrc`, `~/.tmux.conf`, and `~/.Rprofile` (luckily these are all kept [in version control](https://github.com/vsbuffalo/dotfiles)). Vim-R-Plugin also has options to use AppleScript, and defaulted to using XTerm in X11. I wanted a more minimal configuration.

## Installation and Basic Usage

Requires: 

 - MacVim/Vim (installed via Homebrew)
 - R (installed via Homebrew)
 - tmux (installed via Homebrew)
 - [Vim-R-plugin](https://github.com/vim-scripts/Vim-R-plugin) (installed via [Vundle](https://github.com/gmarik/vundle/) - see below)

After installing the required programs, install Vundle. Vundle is a terrific plugin manager for Vim. After Vundle is installed, simple add:

    Bundle 'vim-scripts/Vim-R-plugin'

and run `:BundleInstall`. As an aside, if you're like me and find yourself tinkering with your `~/.vimrc` frequently, it's easier to edit it with `:e $MYVIMRC` (but tab completion after `$MY` works) and load with `:so $MYVIMRC`. 

Then, add the following to your `~/.vimrc`:

    " R script settings
    let maplocalleader = ","
    vmap <Space> <Plug>RDSendSelection
    nmap <Space> <Plug>RDSendLine
    let vimrplugin_applescript=0
    let vimrplugin_vsplit=1

Then, start tmux with:

    $ tmux new-session -s r-devel

and navigate to an R file. Open it with `vim your-file.R` (note too that MacVim would work here too — tmux allows for this, but your system clipboard will break since it's running from within tmux). Enter some lines of R, and then start your R session with `,rf`, which should split your windows:

![Vim and Tmux emulate an R IDE](http://i.imgur.com/1ML8izs.png)

Now, the follow commands are useful in sending commands to R:

    ,l — send current line
    ,fd — send function on current line (and body below) to R
    ,se — send current selection (and echo)
    ,pe — send current paragraph (and echo)
   
There are many more in [Vim-R-plugin's documentation](http://www.lepem.ufc.br/jaa/r-plugin.html#r-plugin-use).

Note that shifting your cursor to the command prompt is down with your tmux command. I've swapped the default `C-b` to GNU Screen's default `C-a`, so I shift focus with `C-a o`.

One advantage that this approach has over Emacs ESS is that if you need to restart Vim, R is running completely externally. Your R session will persist after closing Vim. At this point though, I'm not sure how to tell Vim (through Vim-R-plugin) to use an existing R session.

Overall, this solution works, but still lacks features compared to ESS and is buggy (likely due to a much smaller community). RStudio is a better overall environment for R development, but lacks a good editor (even with their Vim bindings). Hopefully better solutions for Vim R users will be developed in the future.

Please feel free to update this document with solutions that work for you, or tweet me at [vsbuffalo](http://twitter.com/vsbuffalo).