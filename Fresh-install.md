## Fresh install
Get the [latest (last) i686 base](https://mirror.msys2.org/distrib/i686/msys2-base-i686-20200517.tar.xz).  Or, if you don't mind getting my repackaging of it, [a self-extracting version](https://github.com/jeremyd2019/msys2-installer/releases/download/2020-05-17/msys2-base-i686-20200517.sfx.exe).

Extract it.

Edit msys32/etc/post-install/07-pacman-key.post and comment out the `pacman-key --refresh-keys` line.  The version of gnupg included points to no-longer-present keyservers, so this is destined to fail, and waste time.

Run `msys32\msys2_shell.cmd -defterm -no-start -c 'true'` to get the post-install scripts out of the way.

Run `msys32\msys2_shell.cmd -defterm -no-start -msys2` to get a shell.

**_FIRST THING_** you need to do is `pacman -U https://mirror.msys2.org/msys/i686/msys2-keyring-r21.b39fb11-1-any.pkg.tar.xz`.  Do this before trying to sync pacman or anything, and life will be much easier.

Edit /etc/pacman.conf, add the following *before* `[msys2]` section.
```ini
[build32]
Server = https://github.com/jeremyd2019/msys2-build32/releases/download/repo
SigLevel = Optional
```

Run `pacman -Syu`, taking default answers.  Kill all running msys2 processes.  

Run `msys32\autorebase.bat`.

Restart the shell, run `pacman -S --neeeded vim etc-update`.  Run `EDITOR=vim etc-update`, select /etc/pacman.conf, and merge, selecting `r`ight for everything but the addition of `[build32]` where you have to `eb` (edit both), and put `[build32]` section after `[ucrt64]` and `[clang64]`.  After the merge is completed, select `-5` to update all the mirrorlists.  Then run `pacman -Syu` again, taking default answers.

You should now be ready to go with a fresh msys2 i686 install!