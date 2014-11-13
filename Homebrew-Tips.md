## Allow homebrew to use bottles:

    $ xcode-select --install

## Clear out dependencies for a formula

    $ brew deps <formula> | xargs -n1 brew rm

## Send all logs to Gist:

    $ brew gist-log <formula>



