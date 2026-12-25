# Cumbuca Dev defaults

[Versão em Português](/README.md)

This repository holds the organization profile and the files GitHub applies by default to every public
Cumbuca Dev repository.

| File | Purpose |
| --- | --- |
| [profile/](/profile) | Organization home page |
| [CODE_OF_CONDUCT_EN.md](/CODE_OF_CONDUCT_EN.md) | Code of Conduct |
| [CONTRIBUTING_EN.md](/CONTRIBUTING_EN.md) | Contributing guide |
| [.github/ISSUE_TEMPLATE/](/.github/ISSUE_TEMPLATE) | Issue forms and routing links |
| [.github/pull_request_template.md](/.github/pull_request_template.md) | Pull Request template |
| [.github/FUNDING.yml](/.github/FUNDING.yml) | Sponsor button |

## How it works

- A default only applies when the repository does **not** have its own file. To customize, create the
  file in the repository. To go back to the default, delete it.
- If a repository has any template or `config.yml` in `.github/ISSUE_TEMPLATE/`, **none** of the
  templates here show up in it. That is the case for `actionando`, `agenda-palestrinha`, `blog` and
  `comunidade`.
- Issues are created in the repository the person is in. The `config.yml` links send subjects that have
  their own home (events, blog, volunteering) to the right repository.
- The templates use the `bug`, `enhancement` and `documentation` labels. They must exist here and in the
  target repository; otherwise the issue is created without a label.
- Inherited files do not appear in each repository's file list or clone, so always use full links
  (`https://github.com/cumbucadev/.github/blob/main/...`) to reference them.
- `LICENSE`, `CODEOWNERS`, `dependabot.yml` and workflows are **not** inherited. Each repository needs
  its own; the ones here apply only to this repository.

Official documentation:
[default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
