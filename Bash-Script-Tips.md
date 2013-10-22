## Robust Bash Scripts

Should be loud. Use:

    set -e
    set -u
    set -o pipefail

These come from the article [Writing Robust Bash Shell Scripts](http://www.davidpashley.com/articles/writing-robust-shell-scripts/) and [Shaun Jackman](https://twitter.com/sjackman).

## Checking File and Directories Exist

I use:

    check_file_exists() {
        if [ ! -f "$1" ]; then
            echo "[trim.sh] error: file '$1' does not exist." >&2
            exit
        fi
    }

    check_dir_exists() {
        if [ ! -d "$1" ]; then
            echo "[trim.sh] error: directory '$1' does not exist, creating it." >&2
            mkdir -p $1
        fi
    }

## Check Programs are in Path

Do no use `which` — it is not portable. `command -v` works better. For example:

    ((command -v scythe && command -v sickle && command -v seqqs) > /dev/null) || \
    (echo "[trim.sh] error: either scythe, sickcle, or seqqs is not in your $PATH" && exit 1)

## Time Steps of Your Script

Use:

    # time trimming process process
    T="$(date +%s)"
    
    # ... stuff goes here
    
    T="$(($(date +%s)-T))"
    echo "[trim.sh] $SAMPLE_NAME took seconds: ${T}"



