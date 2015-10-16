# I can't install pm2 version 0.10 / fsevents prevents the install

`fsevents` is an optional dependency, only useful for MacOS.

If you are using npm version 3.x, it may prevents the rest of the dependencies to install.
Use a version 2.x of npm, and it should work.
