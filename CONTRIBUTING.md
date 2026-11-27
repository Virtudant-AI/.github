# Contributing

Thank you for your interest in contributing to Virtudant AI's projects. By participating, you are expected to follow our [Code of Conduct](https://github.com/Virtudant-AI/.github/blob/main/CODE_OF_CONDUCT.md).

## Before you start: forks

Many of our repositories are forks of other open-source projects.

- **Your change is meant for the original (upstream) project:** contribute it there, following that project's rules.
- **Your change is specific to Virtudant AI's version:** contribute it to our repository. Follow the project's technical conventions for setup, style and tests.

## Security problems

**Do not report security problems in public issues, pull requests or discussions.** Follow our [Security Policy](https://github.com/Virtudant-AI/.github/blob/main/SECURITY.md). If a repository has its own security file, read the policy's section about forks to find out where to report.

## Bugs, features and documentation

Use the issues of the repository concerned, where they are enabled. Search the existing issues first.

- **Bug reports:** include the steps to reproduce the problem, what you expected, what happened, and your device, operating system and version. Add logs or screenshots if they help, after removing any private information.
- **Feature suggestions:** describe the feature and the problem it solves.
- **Documentation fixes:** small fixes can go straight to a pull request.

## Pull requests

1. Fork the repository and create a branch from its default branch.
2. Keep the change focused. Check the project's README for setup and test instructions.
3. Test your change. Add or update tests where appropriate.
4. Open a pull request that explains what changed and why.

A maintainer needs to review your pull request, and any automated checks need to pass.

## Multi-AI

These notes apply to [V-MULTI-AI](https://github.com/Virtudant-AI/V-MULTI-AI).

- **Setup:** see the [README](https://github.com/Virtudant-AI/V-MULTI-AI#readme).
- **Flutter app:** run Flutter commands, such as `flutter pub get` and `flutter test`, from the `app/` directory.
- **Python backend:** if you edit a `.pyx` file, run `python scripts/regen_cython.py` with the Cython version given in the README. Commit the updated `.c` file with your change. An automated check confirms that they match.
- **Sign-off:** certify each commit under the [Developer Certificate of Origin](https://developercertificate.org/) by adding a `Signed-off-by` line with `git commit -s`. There is no contributor license agreement.
- **License:** your contributions are licensed under the project's [license](https://github.com/Virtudant-AI/V-MULTI-AI/blob/main/LICENSE).
