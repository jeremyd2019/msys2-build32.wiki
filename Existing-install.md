## Existing install

For an existing, up-to-date msys2 i686 install (as up-to-date as it gets anyway on the official packages).

Edit /etc/pacman.conf, add the following *before* `[msys2]` section.
```ini
[build32]
Server = https://github.com/jeremyd2019/msys2-build32/releases/download/repo
SigLevel = Optional
```

Run `pacman -Syu`, taking default answers.  Kill all running msys2 processes.  Restart the shell, update config files from their .pacnew versions (if you don't know how to do that, look at the [[Fresh install]] page but beware you don't wipe out any of your existing config customizations!).  Run `pacman -Syu` again, taking default answers.
