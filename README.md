# crostini-capture

`ccap` (Crostini Capture): run a shell command in Crostini, see its output, and have the command plus its output copied to the ChromeOS clipboard so you can paste it into a browser.

By default `ccap` copies with an OSC 52 escape sequence sent to the terminal, so it needs nothing installed and doesn't depend on the X or Wayland clipboard bridge.

For why I wrote it and how it came together, see the blog post [Chromebook Linux & AI: Crostini & Paste Buffer, for a Kinder, Gentler Workflow](https://dot-star.blogspot.com/2026/12/chromebook-linux-ai-crostini-paste.html).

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

After copying, `ccap` prints a footer naming the backend it used, for example `── copied 3 lines to clipboard (osc52) ──`.

### Choosing a clipboard backend

| Backend | Flag | `CCAP_BACKEND` | How it copies |
|---|---|---|---|
| OSC 52 (default) | `-o` | `osc52` | escape sequence written to the terminal |
| xclip | `-x` | `xclip` | X clipboard, bridged to ChromeOS by Sommelier |
| wl-copy | `-w` | `wl` | Wayland clipboard (given up after 5 seconds) |

```sh
ccap -x ls                      # force xclip for one command
export CCAP_BACKEND=xclip       # or make it your default
ccap -o ls                      # a flag beats CCAP_BACKEND
ccap -fx uname -a               # options combine
ccap -- -weird-command          # -- ends ccap's options
```

Options must come before the command; anything after the first non-option belongs to the command, so `ccap ls -la` works as expected. A flag beats `CCAP_BACKEND`, which beats the default. An unknown `CCAP_BACKEND` value is an error. If the chosen backend fails, `ccap` says so and doesn't try another one.

## Install

Run these in the Linux terminal on your Chromebook.

1. Install `git`:

   ```sh
   sudo apt update && sudo apt install -y git
   ```

   `xclip` is optional. You only need it if you want the `xclip` backend (`sudo apt install -y xclip`).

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

**Why OSC 52.** Crostini apps reach the ChromeOS clipboard through Sommelier, which bridges the X and Wayland clipboards. On Debian 13 (trixie) under Crostini that bridge can break: `xclip` holds the text (`xclip -o` shows it) but ChromeOS never receives it, even for a plain `echo x | xclip -selection clipboard`, and the problem survives restarting Linux and rebooting. `wl-copy` simply hangs. OSC 52 skips the bridge: `ccap` sends the base64-encoded text to the ChromeOS Terminal, which puts it on the clipboard itself. The `xclip` and `wl` backends remain in case the bridge gets fixed.

**OSC 52 caveats.**

- The text goes to `/dev/tty`, so it works when `ccap`'s output is piped or redirected, but not without a terminal (for example from cron). In that case `ccap` reports the failure.
- The terminal doesn't confirm receipt, so "copied" means the sequence was sent. If your terminal doesn't support OSC 52, nothing reaches the clipboard and no error appears.
- Terminals limit escape-sequence size. The ChromeOS Terminal's limit isn't documented, so `ccap` warns when the encoded text is over 100,000 bytes (about 75 KB of output).
- Inside tmux, `ccap` wraps the sequence for passthrough. tmux 3.3 and later need `set -g allow-passthrough on` in `~/.tmux.conf`.
- GNU screen isn't supported.

## Credits

Written with [Claude Code](https://claude.com/claude-code) (Claude Opus 5.5). The commits are co-authored by Claude.

## License

MIT
