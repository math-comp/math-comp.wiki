- [Nix installation](#nix-installation)
- [Use MathComp with nix](#use-mathcomp-or-extras-with-nix)
- [File edition with `emacs` or `coqide`](#File-edition-with-emacs-or-coqide)

# Nix installation

NB: this section overlaps with the [documentation of the rocq-nix-toolbox](https://github.com/rocq-community/coq-nix-toolbox/blob/master/README.md).

Follow the instructions at https://nixos.org/download.html.

Pre-requisite for the rest. Needs to be done once on a machine.

You should run the scripts under your usual user account, not as root.

The script will invoke `sudo` as needed.

At the end of the installation, a message explains that several environment variables have to be set before you get a working environment.
The simplest way to do so is to **log out from your X session and log in again**.

**To get most coq and mathcomp some packages faster**,
Setup nix once and for all:
```sh
nix-env -iA nixpkgs.cachix
cachix use coq # might require to add the user as trusted
cachix use coq-community
cachix use math-comp
```

# Use MathComp with nix

In a directory containing a `default.nix` or `shell.nix` file:
```bash
nix-shell
```
[NB: exception: for MathComp-Analysis, do `nix-shell --argstr job mathcomp-analysis-single`,
 as of [2026-06-08] this is a temporary situation, that should be fixed soon by
 [PR 1993](https://github.com/math-comp/analysis/pull/1993)]

- This will download and build the required packages, wait until you get a shell.
- You need to type this command every time you open a new terminal.

If appropriate configuration files are present at the root of the directory, you should now be a in context where you can develop on the current library.

You are now in the correct work environment. You can run `make` and do whatever you are accustomed to do with Rocq.

## Nix Example: Work with the last version of the rocq-nix-toolbox

```coq
nix-shell https://github.com/rocq-community/coq-nix-toolbox/archive/master.tar.gz --arg do-nothing true
```

## Nix Example: Instantaneously work on a branch

```bash
TMP=$(mktemp -d) # or wherever you like
git clone -o upstream -b master https://github.com/math-comp/math-comp $TMP && cd $TMP
nix-shell --run cachedMake # Wait about one minute (it is an optimization but you really want it)
nix-shell --run "emacs mathcomp/field/galois.v" # add "--arg withEmacs true" if you do not have emacs & PG installed
```

## Nix Example: Work with MathComp-Analysis master and MathComp master

Look at `.nix/config.nix`. Confirm the existence of `bundles."master"`. Execute:
```bash
nix-shell --argstr bundle 9.1-master
```

## Getting help

Once inside a nix shell, to see your work environment (available packages):
- command `nixEnv` or `ppNixEnv`

More generally, `nixHelp` lists the available commands.

# File edition with `emacs` or `coqide`

If you were already using emacs with proof general, make sure you empty your `coq-prog-name` variables and any other proof general options that used to be tied to a previous local installation of Rocq.

Proof general will rely on the file `_CoqProject`, so you want to make sure that your `.emacs` configuration has not overwritten the `coq-project-filename` either.

If you do not have emacs installed, but want to use it, you can go back call `nix-shell` with the following option
```bash
> nix-shell --arg withEmacs true
```
in order to get a temporary installation of emacs and proof-general. Make sure you add `(require 'proof-site)` to your `$HOME/.emacs`.
