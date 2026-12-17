# pkp-test-vps-ci

Reusable workflows that deploy PKP applications (OJS, OMP, OPS) to the test VPS. They are called from the `test-vps-*` workflows in the application repositories.

## PR deployments

Comment on a pull request (members and collaborators only):

- `/deploy` deploys the PR. The first deploy imports the dataset of the PR's base branch; later deploys update the code and keep the existing database, `files/` and `public/`.
- `/deploy fresh` deploys the PR and re-imports the dataset, replacing all data. Use it after rebasing onto a base branch with new migrations, or to start over.

Closing the PR removes its deployment.
