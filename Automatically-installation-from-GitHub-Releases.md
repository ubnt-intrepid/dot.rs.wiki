```shell-session
$ curl -sL https://raw.githubusercontent.com/ubnt-intrepid/dot.rs/master/scripts/bootstrap.sh \
   | DOT_URL="https://github.com/username/dotfiles.git" \
     DOT_DIR="$HOME/.dotfiles" \
     PREFIX="$HOME/.local" \
     bash -e
```

* Install `dot.rs` into home directory.
* Clone your dotfiles repository from remote 
* Run `dot link`
