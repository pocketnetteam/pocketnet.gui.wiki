## Branches

- `master` — Our main branch. There are accumulated latest and tested functionality.
- `release` — Here we test latest functionality. Potentially unstable code deployed for tests.
- `refactoring/**` — This category is for refactoring tasks.

## Pull request life cycle

![Pull request life cycle](https://user-images.githubusercontent.com/22795961/169362786-51fc9209-c50f-4ddf-8ae4-4cf348c7a6c2.png)

1. Contributor creates **draft pull request** based on `master` branch.
2. When all changes are committed, a pull request is marked as **ready for review**.
3. Developers may **request changes**, contributor does them.
4. When all fixes are done and no visible bugs or code issues are found, the **pull request is deployed** in `release` branch for testing.
5. When testers are checking current `release` branch, issues can be found. Then developers can do **extra requests** in corresponding pull requests to fix any found issue or bug.
6. When all issues are fixed, **pull request is re-deployed** in `release` for checks.
7. If all issues are resolved, the **pull request is accepted** in `master` branch.