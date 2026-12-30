# nix-repo

This is a custom repo that contains every piece of software i publish via nix, it is to make life easier than having a bunch of per project flake inputs for each package.

This is not a open repo, not like the NUR. I only publish software that either I have made or have contributed heavily to.

Each file in `pkgs/` is self-contained, and reimplements the build logic completely independent of the original project.

The only deps are `nixpkgs` and `flake-parts` to allow for cross platform builds.

There is a binary cache that builds for x86_64-linux, more cache targets might be added later.
The cache is hosted on [cachix](https://the-penwing.cachix.org), instructions for setting up a binary cache can be found [here](https://wiki.nixos.org/wiki/Binary_Cache).

## Usage

    nix run git+https://tangled.org/thepenwing.tngl.sh/nix-repo#blackjack-rs
    nix build git+https://tangled.org/thepenwing.tngl.sh/nix-repo#lua-dungeon-crawler

Or add it as a flake input to your system config:

    inputs.the-penwing.url = "git+https://tangled.org/thepenwing.tngl.sh/nix-repo";

then reference `the-penwing.packages.<system>.<name>` or apply
`the-penwing.overlays.default` to your own `pkgs`.
