## Install [gmailieer](https://github.com/gauteh/gmailieer)

    cd
    cd .opt
    git clone gh:gauteh/gmailieer
    cd
    ln -s ~/.opt/gmailieer/gmi .bin/gmi

## First sync

    cd
    mkdir .mail
    cd .mail
    notmuch new
    gmit init aurelien.ooms@gmail.com
    while ! gmi pull -f; do echo retry done


## Auto sync

    systemctl --user enable --now courriel