# st

My build of [st-flexipatch](https://github.com/bakkeby/st-flexipatch): upstream's history with one commit of mine, `monosans build: ...`, on top.

- Add no other commits. Amend that one, keep the list in its message true, and push with `--force-with-lease`. This is why a pull request can't be merged here: open an issue instead.
- Change only what the build needs: `patches.def.h` turns patches on, `config.def.h` configures them, `config.mk` has the libraries, `PKGBUILD` the package. A bug in the code of a patch belongs upstream.
- The colors are those of [Unlit QD-OLED](https://github.com/monosans/unlit-vscode).
- Check a change on Linux: `rm -f config.h patches.h && make`, then run the program under Xvfb. Without the `rm`, `make` keeps the old copies of `config.def.h` and `patches.def.h`. There are no tests.
