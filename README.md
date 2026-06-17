# Economancy

See the [game rules](https://oflatt.github.io/economancy/).

# Installation of Economancy Player

Use the GitHub releases to download a binary for your platform.

On macOS, you may need to run the following command to convince the
system that the binary is safe to run:

```bash
xattr -r -d com.apple.quarantine economancy-aarch64-macosx/
```

# Source

The `Makefile` in the root directory runs Racket sources to create a
`docs` directory, which holds the
[rules](https://oflatt.github.io/economancy/) and card images.

The `player` directory contains an Enconomancy referee and player
implementations in Rhombus, originally for
[CS 6525 at Utah](https://users.cs.utah.edu/~mflatt/cs6525/economancy.html).
See `player/README.txt` for more information.