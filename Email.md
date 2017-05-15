## First sync

    cd
    mkdir .mail
    cd .mail
    notmuch new
    while ! gmi pull -f; do echo retry done


## Auto sync

    systemctl --user enable --now courriel