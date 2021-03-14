```
gem install github_changelog_generator
```
Needs a [github token](https://github.com/github-changelog-generator/github-changelog-generator#github-token)

```
github_changelog_generator --user baresip --project baresip --no-issues --since-tag v1.0.0 -o /tmp/auto_changelog.md
```

- Review the changes and review pull requests without labels (bug, enhancement)
- Look for "Warnings" PRs - needs to added manually