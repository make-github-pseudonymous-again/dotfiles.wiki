## Homepage and new tabs

    systemctl --user enable --now homepage

Point your browser to `http://localhost:7342/newtab.html` (synced by firefox sync feature).

### Prevent white flash

Add the following line to `~/.mozilla/firefox/<user>/chrome/userChrome.css`

    .browserContainer { background-color: #1c1c1c !important; }

and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in `about:config`.

**TODO**: Same for devtools? See also [this gist](https://gist.github.com/aureooms/24ff9dd4c9572788f5115f73082a3fd7).

## Tridactyl

Run `:installnative` in firefox.

Run `:guiset gui none`.

Restart firefox.

## uBlock

Distraction-free lists:

  - [Stack Exchange](https://gist.github.com/aureooms/2c67b28ebec7fc66a0690b7862e8b700)
  - [Youtube](...)