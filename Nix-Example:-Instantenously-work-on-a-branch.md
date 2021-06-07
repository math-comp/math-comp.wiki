# Example of use of the nix toolchain in mathcomp

## Setup nix once and for all (if not already done)
```bash
curl -L https://nixos.org/nix/install | sh
```
- **log out from your X session** and log in again (restarting a terminal or typing the suggested line won't suffice)
- [Troubleshooting here](https://github.com/math-comp/math-comp/wiki/Using-nix#troubleshooting)
## Setup cachix once and for all  (if not already done)
```bash
nix-env -iA nixpkgs.cachix
cachix use coq
cachix use coq-community
cachix use math-comp
```

## Work!

```bash
TMP=$(mktemp -d) # or wherever you like
git clone -o upstream -b master https://github.com/math-comp/math-comp $TMP && cd $TMP
nix-shell --run cachedMake # Wait about one minute
nix-shell --run "emacs mathcomp/field/galois.v" # add "--arg withEmacs true" if you do not have emacs & PG installed
```
That's it!