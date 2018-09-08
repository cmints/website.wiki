# Background
[Example branch](https://github.com/Manvel/cmints-website/tree/example) is used when user run [example project generation command](http://cmints.io/documentation#example-project). It should be updated accordingly to the changes in the `master` branch.

# Updating guideline
- Replace the branch with the master branch
```bash
git checkout example
git reset --hard master
```
- Remove [analytics script](https://github.com/Manvel/cmints-website/blob/master/theme/layouts/partials/head/analytics.ejs)
```bash
git rm theme/layouts/partials/head/analytics.ejs
```
- Remove analytics include from [website](https://github.com/Manvel/cmints-website/blob/master/theme/layouts/partials/head/main.ejs) and [slides](https://github.com/Manvel/cmints-website/blob/master/theme/layouts/presentation/layout.ejs).
```bash
vim theme/layouts/partials/head/main.ejs
vim theme/layouts/presentation/layout.ejs
```