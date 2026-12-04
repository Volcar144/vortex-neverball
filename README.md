# Vortex Arcade edition

This edition packages Neverball Easy, Medium and Hard for 75 local levels. The original controls, music, scoring and replay system are included. Scores and settings are saved in the browser when persistent storage is available.

The Arcade manifest is `arcade.game.json`. Serve `web-export/` over HTTP to play the checked-in build. The launcher reads three parts of the official data file and mounts the three course archives before starting Neverball. The in-game package browser uses an empty local catalog.

The upstream source is [Neverball at 88da5e5](https://github.com/Neverball/neverball/tree/88da5e547fd360d6e8bad7aecbd2eb3906dfba57). The launcher adaptations are in `js/index.html`. To reproduce the export, obtain the three runtime files from [the official web build](https://play.neverball.org/) and the three named archives from its `packages/` directory. Place all six files in a directory and run `python scripts/prepare_arcade.py <directory>`. The script checks their SHA-256 digests before packaging. Upstream documents the native WebAssembly build in `emscripten/ball.mk`. Licensing and third-party notices are in `LICENSE.md` and `doc/legal/`.

# Neverball

![Neverball](https://neverball.org/images/shots/01-neverball-easy/easy-07-01.jpg)

Tilt the  floor to roll a  ball through an obstacle  course within the
given  time.  If  the  ball falls  or time  expires, a ball is lost.

Collect coins to unlock the exit  and earn extra balls.  Red coins are
worth 5.  Blue coins are worth 10.  A ball is awarded for 100 coins.

## Release Notes

Release highlights can be found in [doc/release-notes.md](doc/release-notes.md).

## Documentation

* [LICENSE.md](LICENSE.md): a description of licensing and exceptions
* [doc/install.txt](doc/install.txt): instructions on how to build the
  game from source code
* [doc/manual.txt](doc/manual.txt): a detailed description of how to
  play and configure the game
* [doc/authors.txt](doc/authors.txt): a list of people who have
  contributed to Neverball

## Resources

* [Website](https://neverball.org/)
* [Development](http://github.com/Neverball)
* [Discord](https://discord.gg/HhMfr4N6H6)

## Translation

Neverball uses the gettext approach to translations. We're always
interested in covering more languages. Join the
[Neverball project on Transifex](https://www.transifex.com/neverball/neverball/).
