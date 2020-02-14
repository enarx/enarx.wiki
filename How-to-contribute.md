# Contributing to the Enarx project
The Enarx project welcomes contributions!

We've tried to compile everything you'll need to get involved with the project here, but if anything is unclear, please come talk to us directly.

## Communicating
All project discussion takes place on **Gitter**. Feel free to drop in and say hi! You'll find us here: [![Gitter](https://badges.gitter.im/enarx/community.svg)](https://gitter.im/enarx/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

IRC (currently experimentally bridged to Gitter, via a [matrix room](https://matrix.to/#/!vFlmPpXiSVPXcOgLvz:matrix.org?via=matrix.org)): #enarx on [freenode](https://freenode.net/)

## Meetings
We have daily stand-up meetings every weekday at 11:00-11:30 EST (typically 16:00-16:30 GMT, 17:00-17:30 CET, 08:00 PST), using Bluejeans: [here's the call link](https://bluejeans.com/384678066).

Like everything else Enarx, these meetings are fully public, and you are more than welcome to join us. If you're a new attendee, please introduce yourself! We promise we won't bite. :slightly_smiling_face: We'll also be happy to answer any questions you may have or engage in any discussions you want to bring up about the project.

Otherwise, our usual routine is to have a quick round-the-horn discussion of the team's daily activities, followed by project board review. We discuss a different board each day of the week:
- Monday: Infrastructure
- Tuesday: SEV/kernel
- Wednesday: Triage, conferences, and questions
- Thursday: WebAssembly
- Friday: SGX

## Issues and Bugs
All our work now takes place in the main [enarx/enarx](https://github.com/enarx/enarx) repo. We track different areas of focus via issues and PRs organized into repository projects:
* [SGX](https://github.com/enarx/enarx/projects/3)
* [SEV](https://github.com/enarx/enarx/projects/4)
* [WebAssembly](https://github.com/enarx/enarx/projects/8)
* [Infrastructure](https://github.com/enarx/enarx/projects/6)

We also have a few other boards to track non-technical work:
* [Conferences](https://github.com/enarx/enarx/projects/1)
* Questions (coming soon)

Note: we used to use a organisation-level board for the whole project but have since deprecated it in favour of the specific boards mentioned above. The deprecated board is now marked as such, please don't select it when contributing issues or Pull Requests. It will be removed in the near future (and this note with it :wink:).


### Issue labels
To keep our work organise, we make heavy use of labels. These allow us to quickly see all issues relating to conferences, infrastructure or WebAssembly, for instance.
Here are the labels we use:

- [documentation](https://github.com/enarx/enarx/labels/documentation): Improvements or additions to documentation
- [bug](https://github.com/enarx/enarx/labels/bug): Something isn't working
- [conferences](https://github.com/enarx/enarx/labels/conferences): Opportunities to talk about Enarx
- [duplicate](https://github.com/enarx/enarx/labels/duplicate): This issue or pull request already exists
- [enhancement](https://github.com/enarx/enarx/labels/enhancement): New feature or request
- [expert help needed](https://github.com/enarx/enarx/labels/expert%20help%20needed):This needs special attention from an area specialist.
- [good first issue](https://github.com/enarx/enarx/labels/good%20first%20issue): Good for newcomers
- [help wanted](https://github.com/enarx/enarx/labels/help%20wanted): Extra attention is needed
- [infrastructure](https://github.com/enarx/enarx/labels/infrastructure): Improvements or additions to project infrastructure
- [invalid](https://github.com/enarx/enarx/labels/invalid): This doesn't seem right
- [question](https://github.com/enarx/enarx/labels/question): Further information is requested
- [tech debt](https://github.com/enarx/enarx/labels/tech-debt): Issues that we recognize create technical debt which will need to be addressed later on. Helps to make this obvious and start planning for it.
- [technology/sev](https://github.com/enarx/enarx/labels/technology%2Fsev): All [SEV](https://github.com/enarx/enarx/wiki/SEV-architectural) related issues
- [technology/sgx](https://github.com/enarx/enarx/labels/technology%2Fsgx): All [SGX](https://github.com/enarx/enarx/wiki/SGX-architectural) related issues
- [technology/wasm](https://github.com/enarx/enarx/labels/technology%20wasm): All WASM related issues
- [wontfix](https://github.com/enarx/enarx/labels/wontfix): Issuses that will not be worked on

You can click on a label name to see the issues that have been tagged with it.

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

These checks can be automatically ran locally before pushing to a remote branch. To learn how, check out
[Git environment set up -- On your local machine](#on-your-local-machine).

Alternatively, these checks can be ran manually at any time. Navigate to the top-level of the Enarx
repository and run:

```bash
$ ./hooks/pre-push
```

Or, navigate to the crate(s) of interest within the Enarx repository and run `cargo audit`, `cargo fmt`,
or `cargo test`.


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
* Enable the Enarx test suite -- this will run all our CI tests locally before push:
  * `git config core.hooksPath hooks`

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
If your code fixes a specific issue, mentioning that issue (with \#issue_number) is helpful too. Doing so — by effectively saying something such as: "Fixes #123" — will close the corresponding issue when your PR is accepted.

Once you are ready, click on "Create pull request".

You have just contributed code to the project, thanks!

#### How often to commit, how often to make pull requests?
Our recommendation is to commit incrementally, whether it works or not, and to push it to your *personal* repo.

When your code is at a point at which you're ready to merge it, squash all the "stream of consciousness" commits into a series of logical commits. This helps maintain a history of code changes that is both truthfull and readable to others.


### Keeping your code up to date with the project's code
As the project keeps moving, the code base will change. Once changes have been made to the Enarx repo, to keep your local version of the code up to date:
* [Sync the fork](https://help.github.com/en/articles/syncing-a-fork):
  * `git fetch upstream`
* Ensure you are on your master branch:
  * `git checkout master`
* Make sure your local master branch is up to date with the upstream (that any commits you've made that aren't already in upstream/master are replayed on top of that other branch):
  * `git rebase upstream/master`

From then on, you can go on to making changes again on your working branch, committing them etc..
