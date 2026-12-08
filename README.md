# crostini-clipboard

`ccap` (Crostini Capture): run a shell command in Crostini, see its output, and have the command plus its output copied to the ChromeOS clipboard so you can paste it into a browser.

```sh
ccap ls -la
ccap 'dmesg | tail -20'   # quote pipelines
make 2>make 2>&1 | ccap         #1 | ccap          # or pipe into it
ccap -f uname -a          # wrap in ``` fences
```

Install: `ln -s "$PWD/ccap" ~/.local/bin/ccap`

Notes: this uses `xclip`. In Crostini, `wl-copy` hangs because of the Wayland bridge (sommelier), so it isn't used.

License: MIT
