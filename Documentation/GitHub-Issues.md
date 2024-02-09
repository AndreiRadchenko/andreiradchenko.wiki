# GitHub Issues for code documentation

Ones you have faced with issue in project development it is good idea to document it and its solution in **<mark>issues</mark>** section on github.

1. Create issue on github. Add **description** section, react-native version, Output of `npx react-native info`, steps to reproduce, screenshots. You can assign dev for issue, add label.
2. #CrossLinking: Issue ID can be referenced inside commit message. Inside commit message insert #4 - ID number of issue. So you can follow issue from commit.

```
git commit -m 'fix: Fix the issue #4'
```

3.  If issue has keyword "fixes" and issue ID GitHub will auto-close the issue

```
git commit -m 'fix: This commit fixes #4'
```

4.  Copy commit number that resolve issue into issues comment and it autolinks.

> _this commit resolve issue 35adc78_

## Links

- [Issues workflow explanation](https://www.youtube.com/watch?v=TKJ4RdhyB5Y) (Youtube)
