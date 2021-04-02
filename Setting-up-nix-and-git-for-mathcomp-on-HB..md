# Setting up nix & git for mathcomp on HB.

## Nix setup

Follow the installation procedure documented here:
https://github.com/math-comp/math-comp/wiki/Using-nix#nix-installation-pre-requisite-for-the-rest 

## Github mathcomp repository setup (do only once)

**This is one method among many. You can also work with your own setup, just make sure `upstream` points to `math-comp/math-comp`.** (e.g. `git clone git@github.com:math-comp/math-comp -o upstream` should suffice if you already registered your ssh-key on github).

https://github.com/math-comp/math-comp/wiki/Creating-and-editing-PRs#github-repository-setup-do-only-once

**I strongly advise you setup `push.default` git option to `current`**

## Checkout mathcomp `hierarchy-builder` branch

1. Go to your repo, update the remotes
   ```bash
   cd ~/git/math-comp/master && git remote update
   ```

2. Create a worktree for the `hierarchy-builder` branch and go there
   ```bash
   HB=hierarchy-builder
   git worktree add -b $HB ../$HB upstream/$HB && cd ../$HB
   ```

3. Start working.

     I strongly advise you work inside mathcomp's dedicated nix-shell by running
   ```bash
   nix-shell
   ```
      from the root of the repository (otherwise you will need to install HB by hand and update it by hand if we need to change it).

     Before touching any file, and before compiling, inside the nix-shell, try to run
   ```bash
   cachedMake
   ```
      - if it starts with `these paths will be fetched`, you just skipped ~10min of compilation of mathcomp.
      - otherwise, interrupt and go back to manual compilation: `make -j8 -k -C mathcomp`

4. Working on a file using one of the three following editors:
   - `coqide`: if you ran `nix-shell` it is available, you can start working with it
   - `emacs`: you can run your own emacs if you installed proof-general and set the `coq-prog-name` variable to `coqtop`.
      Optionally, if you do not have emacs or proof-general installed you can run `nix-shell --arg withEmacs true` to get a preconfigured emacs (independent from your `$HOME` configuration).
   - `vscode`: you can install `vscode` with the `vscoq` extension, if you ran it from inside the `nix-shell` it should be ready to use.

5. If you make changes to some files, commit before you stop working. Make sure rebase on top of the shared branch now and then.
   ```bash
   git pull -r upstream hierarchy-builder
   ```

6. When you are ready to submit your work, 
   - push it 
     ```bash
     git push upstream hierarchy-builder # DO NOT FORCE
     ```
   - if this failed, rebase on top of the current state of the branch
     ```bash
     git pull -r upstream hierarchy-builder
     ```
     resolve potential conflicts (they should only occur `mathcomp/Make`) and try to push again.
   - then go to [#733](https://github.com/math-comp/math-comp/pull/733) and tick/untick the appropriate boxes.


