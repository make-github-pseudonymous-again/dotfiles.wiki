## Using `gnome-keyring` with PAM

See [here](https://github.com/make-github-pseudonymous-again/blog/blob/master/content/post/2018-06-19-automatically-unlock-gnome-keyring-on-login-with-arch-linux.md) for setup.

### gnome keyring git password integration

From https://wiki.archlinux.org/index.php/GNOME/Keyring#Git_integration

    git config --global credential.helper /usr/lib/git-core/git-credential-libsecret

## [DEPRECATED] Using `ssh-agent`

> This method only take cares of ssh passwords. It is strongly advised to use the PAM/gnome-keyring method which handles all kinds of passwords and secrets.

    systemctl --user enable --now ssh-agent