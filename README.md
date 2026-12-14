🇬🇧 [en](README.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](README.hu.md)

# GitHub Community Health Files

*Default [community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
for all my open-source projects.*

This repository provides **default community guidelines** and **issue and pull
request templates** for my project repositories. GitHub uses the supported
community health files as defaults when a project has no corresponding files
of its own. A project with its own issue templates or template configuration
uses its own issue template set.

The governance model is a shared guide. Projects can link to it or include their
own copy. For code-owner reviews, each project repository needs its own CODEOWNERS file.

The goal is to ensure that every project operates with consistent standards and 
contribution processes.

## What guidelines does it include?

- **[Code of Conduct](CODE_OF_CONDUCT.md)**: defines the expected behavior of contributors.
- **[Contribution Guide](CONTRIBUTING.md)**: instructions for contributors on how to participate in
the project.
- **[Governance Model](GOVERNANCE.md)**: describes the project’s governance structure (roles, 
responsibilities, decision-making).
- **[Security Policy](SECURITY.md)**: guidance on reporting vulnerabilities and handling 
supported versions.
- **[Support and Help](SUPPORT.md)**: explains where and how users can request help, and what 
level of support the project can provide.

## What additional templates does it store?

- **Issue templates**: the following categories are available. The default
[configuration](.github/ISSUE_TEMPLATE/config.yml) disables blank issues.
    - [bug reports](.github/ISSUE_TEMPLATE/bug.yml)
    - [maintenance suggestions or issues](.github/ISSUE_TEMPLATE/chore.yml)
    - [documentation suggestions or issues](.github/ISSUE_TEMPLATE/documentation.yml)
    - [feature requests](.github/ISSUE_TEMPLATE/feature.yml)
    - [localization suggestions or issues](.github/ISSUE_TEMPLATE/localization.yml)
    - [questions related to project usage](.github/ISSUE_TEMPLATE/question.yml)
    - [refactoring suggestions](.github/ISSUE_TEMPLATE/refactoring.yml)

- **[Pull Request template](.github/PULL_REQUEST_TEMPLATE.md)**: defines the accepted structure and required
sections for pull requests.

- **[CODEOWNERS](.github/CODEOWNERS)** defines which individuals or teams are
responsible for files and directories in this repository. In each project,
GitHub uses the project's own CODEOWNERS file to:
    - Automatically request reviews from the designated code owners
    - Enforce that merges require approval from code owners (if branch 
protections are configured)
    - Determine who maintains specific components or paths 

- **[FUNDING.yml](.github/FUNDING.yml)** provides default sponsorship or funding
settings. All funding options are currently disabled.
