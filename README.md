# crostini-capture

`ccap` (Crostini Capture): run a shell command in Crostini, see its output, and have the command plus its output copied to the ChromeOS clipboard so you can paste it into a browser.

```sh
ccap ls -la
ccap 'dmesg | tail -20'   # quote pipelines
make 2>&1 | ccap          # or pipe into it
ccap -f uname -a          # wrap in ``` fences
```

The copied text looks like this:

```
$ ls -la
total 8
...
```

If the command fails, a final `[exit N]` line is added, and `ccap` exits with the same status.

## Install

Run these in the Linux terminal on your Chromebook.

1. Install `xclip` and `git`:

   ```sh
   sudo apt update && sudo apt install -y xclip git
   ```

2. Clone the repo:

   ```sh
   git clone https://github.com/kkostrzewa/crostini-capture.git ~/crostini-capture
   ```

3. Link `ccap` into `~/.local/bin`:

   ```sh
   mkdir -p ~/.local/bin
   ln -s ~/crostini-capture/ccap ~/.local/bin/ccap
   ```

4. Check that it's on your PATH:

   ```sh
   command -v ccap
   ```

   If that prints nothing, add `~/.local/bin` to your PATH and reload your shell:

   ```sh
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

   (On Debian, `~/.profile` adds `~/.local/bin` automatically, but only if the folder already existed when you logged in. Opening a new terminal is usually enough.)

5. Try it:

   ```sh
   ccap echo hello
   ```

   Then press Ctrl+V in a browser tab. You should see `$ echo hello` and `hello`.

To update later, run `git -C ~/crostini-capture pull`. The link means you don't have to reinstall.

## Notes

`ccap` uses `xclip`. In Crostini, `wl-copy` hangs because of the Wayland bridge (sommelier), so `ccap` doesn't use it.

## Credits

Written with [Claude Code](https://claude.com/claude-code) (Claude Opus 5.5). The commits are co-authored by Claude.

## License

MIT
