- [Nix installation (pre-requisite for the rest)](#nix-installation--pre-requisite-for-the-rest-)
- [Use mathcomp or extras with nix](#use-mathcomp-or-extras-with-nix)
- [Make your own package](#make-your-own-package)
- [Troubleshooting](#troubleshooting)
- [More on this nix-shell](#more-on-this-nix-shell)

# Nix installation (pre-requisite for the rest)

  - To install it on a single-user unix system where you have admin
    rights, just type:

    ```sh
    $ curl -L https://nixos.org/nix/install | sh
    ```

    You should run this under your usual user account, not as
    root. The script will invoke `sudo` as needed. See [Troubleshooting](#error-when-installing-nix) in case of error.

    For other configurations (in particular if multiple users share
    the machine) or for nix uninstallation, go to the
    [appropriate section of the nix manual](https://nixos.org/nix/manual/#ch-installing-binary).

  - At the end of the installation, a message explains that several environment variables have to be set before you get a working environment.
    The simplest way to do so is to **log out from your X session and log in again**.
    See [Troubleshooting](#source-without-logging-out) if you prefer
    not to terminate your session.

  - (Optional) To get some packages faster, do
    ```sh
    nix-env -iA nixpkgs.cachix
    cachix use math-comp
    ```

  - **These steps only need to be done once on a same machine.**

# Use mathcomp or extras with nix

## In any context, anywhere, now.
This provides a context with mathcomp and extra packages bigenough, finmap, multinomials, analysis and coqeal (if possible).
```bash
nix-shell https://math-comp.github.io/nix
```
If you provided no more arguments the cached binaries and vo should be downloaded and **you should be set within a minute!**

See [more on this nix-shell](#more-on-this-nix-shell).

## In a directory containing a `default.nix` or `shell.nix` file.
```bash
nix-shell
```
If a appropriate configuration files are present at the root of the directory, you should now be a in context where you can develop on the current library.

# Make your own package

## Locally

1. Download the latest `default.nix`
```bash
$ nix-shell https://tinyurl.com/math-comp-nix --run nixDefault > default.nix
```

2. Declare your package name
```bash
$ echo '"mathcomp-mypackage"' > package.nix
```

3. Write the specific `config.nix`, e.g.
```
pkgs: {
  coq = "8.10"; # optional, if you want to override the default coq version
  mathcomp = "1.10.0"; # optional, if want to override the default mathcomp version
  mathcomp-real-closed = "1.0.3"; # optional, if you want to override other packages, e.g. real-closed
  mathcomp-mypackage = {
    # the name above must match the one in package.nix, required only if nix does not know about it
    src = ./.; # required
    # and optionally list of dependencies, which will be transitively closed e.g. real-closed
    propagatedBuildInputs = with pkgs.coqPackages [ mathcomp-real-closed ];
  };
}
```
  
## Sharing a package on nixpkgs

Clone https://github.com/NixOS/nixpkgs and edit `pkgs/development/coq-modules/mathcomp/extra.nix` following [the instructions in the header](https://github.com/NixOS/nixpkgs/blob/f42b3aca77766545e6bf136580c55183373ac4a2/pkgs/development/coq-modules/mathcomp/extra.nix#L46-L66).

# Troubleshooting

## Error when installing nix

You may experience errors when installing nix.  If the installation
stops with an error message similar to the following one

> ...
> installing 'nix-2.2.2'
> error: cloning builder process: Operation not permitted
> error: unable to start build process
> ...

it may be fixed by the following command (tested with Debian 9.9):

```
sudo sysctl kernel.unprivileged_userns_clone=1
```
## Error when executing make

If the environment variable COQBIN is set, it is likely to point
to the wrong binaries. If set, do:

```
export COQBIN=$(which coqtop | xargs dirname)/
```

## Source without Logging out

Nix needs the user to set several environment variables and
the nix installer appends a command for this purpose to the user's `.profile`.
The Nix environment variables can actually be set from within any
shell by sourcing the appropriate file:

```
. ${HOME}/.nix-profile/etc/profile.d/nix.sh
```

# More on this nix-shell

## Options

This `nix-shell https://tinyurl.com/math-comp-nix` command could **optionally** take additional arguments:
```bash
--argstr package your-package-name                       # to specify your own package
--arg    config  '{coq = "x.y";  mathcomp = "x.y.z";}' # to change the versions of coq and mathcomp
```
- if your arguments are not "too exotic" (TBD), the cached binaries and vo should be downloaded and you should be set within a minute!
- if `your-package-name` is in `pkgs.coqPackages` in the currently used repository (cf https://github.com/math-comp/math-comp-nix/blob/master/default.nix#L2), it will use the derivation from there.
- For `mathcomp`, instead of `"x.y.z"`, you may use any branch name (e.g. `"master"`) or a local path (e.g. `./.` or `~/git/math-comp/your-local-branch`)
- You can also add to `config` the version, revision or path of other mathcomp packages you would like to use. e.g. `coqeal = "master";` or `finmap = ~/git/finmap/your-local-branch;` etc
- You can also call `nix-build` instead of `nix-shell` to build a package instead of getting a context for it.

## In shell commands

Once inside a shell,
- you can access the available packages with the command `nixEnv`

## Examples

- Get a shell for your local package my-package against the master version of finmap, with coq 8.10 and mathcomp 1.11.0+beta1.
  ```
  nix-shell https://math-comp.github.io/nix \
    --arg override  '{
        coq = "8.10";
        mathcomp = "1.11.0+beta1";
        mathcomp-finmap="master";
      }' \
    --arg '{config.package = "my-package";}'
  ```