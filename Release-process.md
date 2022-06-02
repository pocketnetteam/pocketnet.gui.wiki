***
###### Language: [English](#) | [Русский](https://github.com/pocketnetteam/pocketnet.gui/wiki/%D0%9F%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81-%D1%80%D0%B5%D0%BB%D0%B8%D0%B7%D0%B0)
###### Version: ` 0.1 ` (02 june 2022)
***

## Branches

- `master` — Our main branch. There are accumulated latest and tested functionality. Use it as base.
- `release` — Assembly branch for release. Never base on this branch. Potentially unstable code deployed for tests.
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

## How to accept pull request
1. Determine what type of contribution is received and mark the pull request with correct tags. If the title is difficult to understand, fix it.
2. Look where is the pull request targeted. It must be `master`.
3. If developer need to contact with contributor to resolve some issues, bugs or provide some explications or descriptions related to the pull request, it is better to do it in the comments. In this case, all communications are registered and if something happens, another developer can proceed the merge of the pull request without any problems.
4. Make sure that contributor synchronized the pull request with the latest work made on the target branch. This work must be done by the contributor. In rare cases, it can be done by the assignee developer.
5. Before merging in `master`, pull request functionality must be checked by testers team. Clone pull request in branch and squash it in corresponding `release` branch. Name the commit as `Deployed #100 for testing` where `#100` is ID of pull request.
6. After testers are confirmed that no issues are found, squash-merge the pull request into `master`. Name the squash with an easy-to-understand title. Don't forget to mention pull-request ID for reference. Keep the source branch about 1 month, to keep the history line. After this period, the source branch can be purged.