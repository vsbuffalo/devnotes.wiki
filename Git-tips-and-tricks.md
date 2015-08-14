## Don't allow anything but fast forward merges:

One can avoid ugly merge commits with this:

    $ git config --global merge.ff only

and if there's not a way to rebase to allow a FF merge, one can use:

    $ git merge --no-ff

See [this note about it](http://aaronbonner.io/post/78444674979/only-allow-git-fast-forward-merges-to-avoid-ugly) and thanks to [Wes McKinney](https://twitter.com/wesmckinn/status/632293806075809792) for sharing it.