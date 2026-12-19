# How PrivateAgent is maintained

[Sahil Dashrath Kadam](MAINTAINERS.md) is the Core Maintainer for this repository. Anyone can propose changes, reproduce a bug, improve documentation or review a pull request.

## Decisions

| Change | Where to start | What the maintainer checks |
| --- | --- | --- |
| Small fix or documentation edit | Open a focused pull request | Accuracy, tests where relevant and scope |
| New feature or breaking change | Describe the problem in an issue | User benefit, alternatives, compatibility and migration |
| New permission, model endpoint or remote action | Explain the data flow and user controls in the proposal | Consent, access boundaries, failure cases and cancellation |
| Security vulnerability | Use the [security policy](SECURITY.md) | Private coordination, a fix and a regression test |

Contributors can challenge a decision with a reproducible example or a different design. The core maintainer weighs the evidence, records the outcome in the issue or pull request and makes the final merge and release decisions. Sensitive details stay private until disclosure is appropriate.

## Maintainer changes

Contributors who regularly review code, help resolve issues and follow the [code of conduct](CODE_OF_CONDUCT.md) can volunteer or be nominated in an issue. With the nominee's agreement, the core maintainer confirms responsibilities in a pull request updating [MAINTAINERS.md](MAINTAINERS.md) and [CODEOWNERS](.github/CODEOWNERS). GitHub access is managed separately.

When a maintainer steps down, hand off open reviews and release responsibilities, update both files and review repository access. Propose governance changes through a pull request.
