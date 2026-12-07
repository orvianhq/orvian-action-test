# orvian-action-test

Test repository for the [Orvian GitHub Action](https://github.com/orvianhq/orvian). Each open pull request changes `package-lock.json` in one way (source host, integrity, tarball, mirror, install script, clean bump) so the Action's behaviour can be checked on real GitHub runners.

Nothing in this repository is installed or executed: there is no `npm install` step, and the Action only reads the lockfile.
