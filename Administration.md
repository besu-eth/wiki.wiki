# Managing Repositories and permissions.
This GitHub organization is managed by a [clowarden](https://github.com/cncf/clowarden) bot that sources permissions from the [besu-eth/governance](https://github.com/besu-eth/governance) project.

Simply add any members, teams, or repos under management to the configuration file, and when the pull request is approved, the changes will be applied.

Creating a new repository is as simple as adding a new repository entry to the clowarden file, and then merge it into the `main` branch of `besu-eth/governance`
