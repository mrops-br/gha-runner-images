# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.10] - 2026-08-26

### ⚙️ Miscellaneous
- **cleanup:** Expose repair-broken-images and translate to English by @melquiadesrodrigues

### 💼 Other
- Merge pull request #30 from mrops-br/dependabot/docker/images/base/ubuntu-26.04 by @melquiadesrodrigues in [#30](https://github.com/mrops-br/gha-runner-images/pull/30)- Merge pull request #31 from mrops-br/release/0.2.10
### 🐛 Fixed
- **base:** Bump trivy and fail fast on every download by @melquiadesrodrigues
- **ci:** Grant actions read so the pipeline can start by @melquiadesrodrigues
- Adopt the repaired image cleanup workflow by @melquiadesrodrigues
### 📚 Documentation
- Bump ubuntu from 24.04 to 26.04 in /images/base by @dependabot[bot]
## [0.2.9] - 2025-12-28

### 🚜 Changed
- Update CHANGELOG.md for v0.2.9 [skip ci] by @github-actions[bot]
### 💼 Other
- Merge branch 'develop' of github.com:mrops-br/gha-runner-images into develop by @melquiadesrodrigues- Merge pull request #29 from mrops-br/release/0.2.9 by @melquiadesrodrigues in [#29](https://github.com/mrops-br/gha-runner-images/pull/29)
## [0.2.8] - 2025-12-28

### 🚜 Changed
- **base:** Update argocd to 3.2.0 by @melquiadesrodrigues
- Update CHANGELOG.md for v0.2.8 [skip ci] by @github-actions[bot]
### 💼 Other
- Merge branch 'main' into develop [skip ci] by @melquiadesrodrigues- Merge pull request #28 from mrops-br/release/0.2.8 by @melquiadesrodrigues in [#28](https://github.com/mrops-br/gha-runner-images/pull/28)
### 🐛 Fixed
- **base:** Readd kustomize to base image by @melquiadesrodrigues

## [0.2.7] - 2025-12-07

### 🚜 Changed
- Update CHANGELOG.md for v0.2.6 by @github-actions[bot]- Changing workflows to reusable workflows by @melquiadesrodrigues in [#22](https://github.com/mrops-br/gha-runner-images/pull/22)- Changing workflows to reusable workflows by @melquiadesrodrigues in [#23](https://github.com/mrops-br/gha-runner-images/pull/23)- Update CHANGELOG.md for v0.2.7 [skip ci] by @github-actions[bot]
### ⚙️ Miscellaneous
- Prevent concurrency builds by @melquiadesrodrigues in [#25](https://github.com/mrops-br/gha-runner-images/pull/25)- Prevent concurrency builds by @melquiadesrodrigues in [#26](https://github.com/mrops-br/gha-runner-images/pull/26)- Prevent concurrency builds by @melquiadesrodrigues
### 💼 Other
- Merge pull request #27 from mrops-br/release/0.2.7 by @melquiadesrodrigues in [#27](https://github.com/mrops-br/gha-runner-images/pull/27)
### 🐛 Fixed
- **base:** Correct docker labels by @melquiadesrodrigues in [#21](https://github.com/mrops-br/gha-runner-images/pull/21)
- **base:** Correct docker labels by @melquiadesrodrigues

## [0.2.6] - 2025-12-01

### 🚜 Changed
- Update CHANGELOG.md for v0.2.5 by @github-actions[bot]
### 💼 Other
- Merge pull request #20 from mrops-br/hotfix/0.2.6 by @melquiadesrodrigues in [#20](https://github.com/mrops-br/gha-runner-images/pull/20)
### 🐛 Fixed
- Fix release summary job by @melquiadesrodrigues
## [0.2.5] - 2025-12-01

### 🚜 Changed
- Update CHANGELOG.md for v0.2.4 by @github-actions[bot]
### ⚙️ Miscellaneous
- Merge main at develop after finishing release by @melquiadesrodrigues- Improve flow to build and push rc images by @melquiadesrodrigues- Improve tagging on releases and hotfixes by @melquiadesrodrigues
### 💼 Other
- Merge branch 'main' into develop by @melquiadesrodrigues- Merge pull request #18 from mrops-br/release/0.2.4 by @melquiadesrodrigues in [#18](https://github.com/mrops-br/gha-runner-images/pull/18)- Merge pull request #19 from mrops-br/hotfix/0.2.5 by @melquiadesrodrigues in [#19](https://github.com/mrops-br/gha-runner-images/pull/19)
### 🐛 Fixed
- Fix build sign final image by @melquiadesrodrigues- Fix sign image on retag job by @melquiadesrodrigues
## [0.2.3] - 2025-12-01

### 🚀 Added
- Add cliff job to update changelog.md by @melquiadesrodrigues- Add workflow to remove old images by @melquiadesrodrigues
### 🚜 Changed
- Update CHANGELOG.md for v0.2.1 by @github-actions[bot]- Update CHANGELOG.md for v0.2.2 by @github-actions[bot]- Update CHANGELOG.md for v0.2.3 by @github-actions[bot]
### ⚙️ Miscellaneous
- **all:** Improve workflows for using git flow by @melquiadesrodrigues in [#6](https://github.com/mrops-br/gha-runner-images/pull/6)
- **dependabot:** Remove old config from dependabot.yaml by @melquiadesrodrigues in [#10](https://github.com/mrops-br/gha-runner-images/pull/10)
- **docs:** Clean references to removed image by @melquiadesrodrigues in [#16](https://github.com/mrops-br/gha-runner-images/pull/16)
- Bump actions/checkout from 4 to 6 by @dependabot[bot] in [#7](https://github.com/mrops-br/gha-runner-images/pull/7)
### 💼 Other
- Merge branch 'main' into dependabot/github_actions/actions/checkout-6 by @melquiadesrodrigues- Merge pull request #1 from mrops-br/dependabot/github_actions/actions/checkout-6 by @melquiadesrodrigues in [#1](https://github.com/mrops-br/gha-runner-images/pull/1)- Merge branch 'main' into develop by @melquiadesrodrigues- Sync develop by @melquiadesrodrigues in [#8](https://github.com/mrops-br/gha-runner-images/pull/8)- Merge pull request #12 from mrops-br/release/0.2.0 by @melquiadesrodrigues in [#12](https://github.com/mrops-br/gha-runner-images/pull/12)- Merge pull request #13 from mrops-br/hotfix/0.2.1 by @melquiadesrodrigues in [#13](https://github.com/mrops-br/gha-runner-images/pull/13)- Merge pull request #15 from mrops-br/hotfix/0.2.2 by @melquiadesrodrigues in [#15](https://github.com/mrops-br/gha-runner-images/pull/15)- Merge pull request #17 from mrops-br/release/0.2.3 by @melquiadesrodrigues in [#17](https://github.com/mrops-br/gha-runner-images/pull/17)
### 🐛 Fixed
- **ci:** Fix release workflow by @melquiadesrodrigues
- **ci:** Correct tagging for release/hotfix branches by @melquiadesrodrigues

### New Contributors
* @github-actions[bot] made their first contribution

## [0.1.0] - 2025-11-30

### 🚀 Added
- **base:** Add base image to be used on workflows by @melquiadesrodrigues

### ⚙️ Miscellaneous
- **all:** Initial test by @melquiadesrodrigues
- Bump actions/checkout from 4 to 6 by @dependabot[bot]
### 💼 Other
- Initial commit by @melquiadesrodrigues- Merge pull request #2 from mrops-br/feature/base_image by @melquiadesrodrigues in [#2](https://github.com/mrops-br/gha-runner-images/pull/2)- Merge pull request #5 from mrops-br/release/0.1.0 by @melquiadesrodrigues in [#5](https://github.com/mrops-br/gha-runner-images/pull/5)
### 🗑️ Removed
- **base:** Remove duplicated triggers and improve trivy parameters by @melquiadesrodrigues in [#3](https://github.com/mrops-br/gha-runner-images/pull/3)

### New Contributors
* @melquiadesrodrigues made their first contribution in [#5](https://github.com/mrops-br/gha-runner-images/pull/5)
* @dependabot[bot] made their first contribution

[0.2.10]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/mrops-br/gha-runner-images/compare/v0.2.3...v0.2.5
[0.2.3]: https://github.com/mrops-br/gha-runner-images/compare/v0.1.0...v0.2.3

<!-- generated by git-cliff -->
