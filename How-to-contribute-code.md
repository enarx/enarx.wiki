# Contributing code to the Enarx project
The Enarx project welcomes contributions!

Would you like to help with the development of Enarx?

This page will guide you towards submiting your first pull request.

There are many different skills needed to build Enarx, from low-level assembly
code for platform-specific enablement (think SGX, SEV, etc.) to kernel-related 
work, from WebAssembly to building and maintaining our infrastracture and automated
integration and testing (CI/CD), and more, so please don't hesitate to try your
hand at any of these or to come and talk to us.

You will find good first issues to work on in our issue tracker, labeled "[good
first issue](https://github.com/enarx/enarx/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)".

#### Note on issue and bug tracking
To get a better understanding of how we track issues and bugs, we recommend you
also read the [How to contribute: bug
reporting](https://github.com/enarx/enarx/wiki/How-to-contribute-bug-reporting) page.

## Code of Conduct
The Enarx project aims to be a welcoming and inclusive community, and to this
end adheres to and enforces the Contributor Covenant code of conduct. You can read it
[here](https://github.com/enarx/.github/blob/master/CODE_OF_CONDUCT.md).

## Code
Contributing code to the Enarx project follows this overall methodology:
1. fork the code to your account
2. make improvements
3. publish them to your account
4. submit improvements using a Pull Request (PR)
   1. make changes as required
5. repeat

With this general plan in mind, there are a few more recommendations you should follow:

1. make sure that everything you're doing is in Github.
   It doesn't matter if it's not perfect. Churn is expected, but we need the code there to start with.
2. ensure that no single issue should take more than 1-2 days to complete.
   If you have an issue that will take more time, then break it down into separate issues, and link them (under the top issue if required).
3. only have 1-3 issues assigned to you at any time.
4. when you complete an issue, submit a PR. Mention that issue in the PR ("closes #123")
5. review other folks' PRs.
6. listen to [Mark](https://github.com/mbestavros), who will be hassling you if the above doesn't happen.

We are always willing to discuss ways to improve this set of guidelines, if for any reason you feel they aren't working.


### Coding style
We adhere to upstream Rust coding style guidelines. For more information about the Enarx coding style, plese refer to our [documentation on this subject](https://github.com/enarx/enarx/wiki/Coding-style).

### Enarx Development Environment set up
These instructions are still a bit minimal, we will make them more complete in the near future.

#### Fedora, Red Hat Enterprise Linux (RHEL)

`musl` is not in the standard repos, so you need to get it from a copr such as
 https://copr.fedorainfracloud.org/coprs/taocris/musl/

To do so:
```bash
# dnf copr enable taocris/musl
# dnf install musl-devel musl-libc-static musl-gcc musl-clang 
```

In addition to `musl`, the `openssl-devel` package is also required:

```bash
# dnf install openssl-devel
```

#### Debian, Ubuntu

Additional packages:
* libssl-dev
* musl-dev
* musl-tools

#### Rust

If Rust is not already installed, please visit [rustup.rs](https://rustup.rs) and follow the Rust project's
official quickstart instructions to install it. It's possible that Rust might be packaged
for your favorite operating system, but `rustup` provides a number of well-supported features
for managing the Rust toolchain and is a preferred and trusted channel for keeping the toolchain
updated beyond what might be available in the package repositories.

With the Rust toolchain installed, add the required target platform like so:

```bash
$ rustup target add x86_64-unknown-linux-musl
```

The Enarx project's continuous integration (CI) pipeline also relies on a few tools within the
Rust ecosystem. Some examples of their uses would be to encourage a consistent coding style and
to regularly check dependencies for any known security vulnerabilities. Contributors are highly
encouraged to install and use these tools while working on Enarx to streamline the contribution process:

##### rustfmt

`rustfmt` may already be installed by `rustup`, however, if it is not, it can be installed like so:

```bash
$ rustup component add rustfmt
```

##### cargo audit

`cargo audit` will scan the `Cargo.lock` for crates with any known security vulnerabilities. Cargo
can install it:

```bash
$ cargo install cargo-audit
```

##### rust-clippy

`clippy` helps check lints. You can install it locally with Cargo:

```bash
$ rustup component add clippy
```

##### toml

`toml` is used by the Enarx CI to verify certain fields are present in Cargo manifests. It can
be installed with Cargo:

```bash
$ cargo install toml-cli
```

### Git environment set up
You will also need to set up your git environment if you haven't already done so.

Here are a few pointers to help you set it up.

#### On the Github side
* Ensure you have an SSH key set up. If you do not, you can generate one with the following command:
  * `ssh-keygen -t ed25519 -C "$(whoami) on $(hostname), generated on $(date -I)"`
Then add it to your Github profile.
* Fork the desired repo on github.com to your user, to be able to work on your own version of the code before submitting it. On any given repo, say [enarx/enarx](https://github.com/enarx/enarx), use the "fork" button at the top right to create a copy of the repo in your Github account.

#### On your local machine
* If you have not already done so, set your username and email:
  * `git config --global user.name "your name"`
  * `git config --global user.email "your.em@il.test"`
* Clone your fork locally:
  * `git clone https://github.com/<your_username>/<enarx_repo>`
* Add an "upstream" remote to your local git repo:
  * `git remote add upstream https://github.com/enarx/<enarx_repo.git>`
* To check the remote repositories: `git remote -v`

### Working on the code
* Create a branch for your work:
  * `git checkout -b <your_working_branch>`
* Make your changes, then add the changed files to the staging area:
  * `git add <file>` (or `git add -a` to take into account all modified files, including deletions)
* Commit your changes:
  * `git commit -m "commit message here"`
* Push your changes:
  * `git push`
* If this is your first commit on your new branch, you will need to create the new branch remotely before pushing to it. This can all be done in one command with: `git push --set-upstream origin <your-branch-name>`. Git should suggest this as a command when a regular push fails.

With this, your code is visible in your personal repo on Github and can be shown to others, for instance.

### Contributing your code
When you consider your code to be ready, you can make a request for that code to be reviewed and, if al goes well, merged into the main code base: a Pull Request (or PR).

On Github, go to your personal repo (the one you `git clone`d earlier) and find the branch you worked on. You can see your branches at: `https://github.com/<your_username>/<enarx_repo>/branches`.

You can then click on  "New pull request".

If your PR includes multiple commits, explain what you are trying to achieve, to give context to the reviewers.
If your code fixes a specific issue, mentioning that issue (with \#issue_number) is helpful too. Doing so — by effectively saying something such as: "Fixes #123" — will close the corresponding issue when your PR is accepted. Make sure to properly link to the issue with the [correct keywords](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords).

Once you are ready, click on "Create pull request".

You have just contributed code to the project, thanks!

#### How often to commit, how often to make pull requests?
Our recommendation is to commit incrementally, whether it works or not, and to push it to your *personal* repo.

When your code is at a point at which you're ready to merge it, squash all the "stream of consciousness" commits into a series of logical commits. This helps maintain a history of code changes that is both truthfull and readable to others.

Also, make sure that your commit messages follow these conventions in order to be clear and maintainable: [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/).

### Keeping your code up to date with the project's code
As the project keeps moving, the code base will change. Once changes have been made to the Enarx repo, to keep your local version of the code up to date:
* [Sync the fork](https://help.github.com/en/articles/syncing-a-fork):
  * `git fetch upstream`
* Ensure you are on your master branch:
  * `git checkout master`
* Make sure your local master branch is up to date with the upstream (that any commits you've made that aren't already in upstream/master are replayed on top of that other branch):
  * `git rebase upstream/master`

From then on, you can go on to making changes again on your working branch, committing them etc..
