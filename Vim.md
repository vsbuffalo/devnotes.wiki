## Resources

- [Habit Breaking, Habit Making](http://vimcasts.org/blog/2013/02/habit-breaking-habit-making/)
- [Jumping long distances](http://vimuniversity.com/samples/jumping-long-distances)
- [Most productive Vim shortcuts](http://stackoverflow.com/questions/1218390/what-is-your-most-productive-shortcut-with-vim/1220118#1220118)
- [Vim Spell Checking](http://robots.thoughtbot.com/vim-spell-checking)
- [Fonts for Powerline](https://github.com/Lokaltog/powerline-fonts.git)
- [Unix as an IDE](http://blog.sanctum.geek.nz/unix-as-ide-editing/) with a section on [editing](http://blog.sanctum.geek.nz/unix-as-ide-editing/)
- [Evil-mode for Emacs Video](https://www.youtube.com/watch?v=Uz_0i27wYbg) great demonstration of Vim's power.

## Help Pages

 - [vim-multiple-cursors](https://github.com/terryma/vim-multiple-cursors#quick-start)
 - [LaTeX-Box](https://github.com/LaTeX-Box-Team/LaTeX-Box/) (though there is better info in `:help latex-box`)

## Todo List

There are a few annoyances I still need to work on optimizing:

 - Emacs `M-q` does really nice word wrapping. This can be used in normal mode with `gqq` or better, `gqip`. However, this changes cursor position, which is a bad side effect.
 - Overwriting the default register. This where I like emacs approach of using a kill ring, rather than a set of registers. 