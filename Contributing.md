Thank you for wanting to contribute to Torque2D!

Torque2D is MIT licensed and maintained by the Torque Game Engines team together with the
community. There is no agreement to sign and no gate to get through — a fork, a branch and
a pull request is the whole of it.

The one thing asked of you is that the contribution is **legally yours to give**: it cannot
contain code that is not compatible with Torque2D's MIT license. Don't paste in code from a
GPL or proprietary project, or anything you don't have the right to relicense.

> **The step-by-step process lives in the repository**, in
> [CONTRIBUTING.md](https://github.com/TorqueGameEngines/Torque2D/blob/master/CONTRIBUTING.md).
> It is kept next to the code so it stays true as the code changes. This page is the
> friendlier introduction and points at everything else worth reading.

## Ways to contribute

You do not have to write C++ to be useful.

* **Report a bug.** A clear report with steps that reproduce it is worth a great deal. Say
  which version or commit, which platform, and what you expected instead.
* **Fix a bug.** Small, self-contained fixes are the easiest contributions to accept.
* **Improve the documentation.** These wiki pages are a separate repository — see
  [below](#improving-this-wiki).
* **Add a feature.** Worth opening an issue first to talk it through, so nobody writes the
  same thing twice or builds something that will not be merged.
* **Write a toy.** The `toybox/` modules are how most people learn the engine by example.

## The short version

1. Fork the repository on GitHub and clone your fork.
2. Branch from **`development`** — that is where all work goes. `master` is the stable
   release branch, and a pull request opened against it will be asked to move.
3. Make your change, and **build and test it** before submitting. The
   [Building from Source](Building) guide covers the build; the tests are `tests\run-unit.ps1`
   and `tests\run.ps1`.
4. Keep the pull request to **one change**. A fix and an unrelated refactor in the same
   request are slower to review and harder to undo.
5. Open the pull request against `development` and say what it does, why, and how you
   tested it.

Continuous integration will build your change on Windows, Linux, macOS, iOS and Android.
It does not run the tests, so run those yourself.

## Where to read more

* **[CONTRIBUTING.md in the repository](https://github.com/TorqueGameEngines/Torque2D/blob/master/CONTRIBUTING.md)**
  — the canonical process, including what CI checks and where new source files must be
  registered.
* **[Pull Requests and Coding Standards](Pull-Requests-Coding-Standards)** — the C++ house
  style, with examples.
* **`TORQUE_SCRIPT.md`** in the repository root — how script is organized in this project.
  Recommendations rather than rules, but the shipped modules follow them.
* **[CODE_OF_CONDUCT.md](https://github.com/TorqueGameEngines/Torque2D/blob/master/CODE_OF_CONDUCT.md)**
  — the Torque Game Engines community code of conduct, which applies here and on the
  forums and Discord.
* **[Cloning the repo and working with Git](Cloning-the-repo-and-working-with-Git)** — if
  the fork-and-branch part above is unfamiliar.

## Improving this wiki

The wiki is its own Git repository, separate from the engine:

```
git clone https://github.com/TorqueGameEngines/Torque2D.wiki.git
```

Every `.md` file at its root is a published page, and the page title is the filename with
hyphens read as spaces. There is no sidebar file — `Home.md` is the hand-maintained index,
so a new page is invisible until it is linked from there.

Small corrections can also be made through the **Edit** button on any wiki page.

## Getting help

* [Torque Game Engines Forums](https://torque3d.org/forums/forum/26-general/)
* [Torque Discord](https://discord.com/invite/qdAZxT4)
