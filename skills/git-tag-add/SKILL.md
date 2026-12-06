--
name: git-tag-add
description: Use it to create a git annotated tag
---

This skill creates an annotated Git tag using semantic versioning. After successfully creating the tag, it pushes the tag(s) to the remote repository.
The needed parameters are:

  - [tag-version] using semantic versioning vx.y.z
  - [message] a description of the tag


The steps are:

- check the preconditions
- list the existing tags
- propose a new tag version to the user
- ask the [message] to the user
- issue the git tag command
- push the tag to the remote repository


Detailed steps:
## Check the preconditions
If preconditions are not met, notify the user and stop.

### Precondition 1:
Verify that you are inside a git reposotory:
```bash
git rev-parse --git-dir
```
If this command replies with: fatal: ... , you are not inside a repository.

### Precondition 2:
Verify that a remote repository exists:
```bash
git remote -v
```

## List the existing tags
In bash, the command to list tags sorted by version is:
```bash
git tag --sort=-version:refname
```

## Propose a new tag-version to the user
If currently there are no tags, then:
  [tag-version] = v0.0.1
Else:
  get the latest tag by issuing the command:
```bash
git tag --sort=-version:refname | head -n1
```
  compose [tag-version], as the [tag-version] of the latest tag, increasing the revision number.
  For example if the latest tag is v4.9.21, then [tag-version] = v4.9.22 , if it does not exist.
  If the latest tag has a different format than vx.y.z, then print the latest tag and ask the user the [tag-version] to use.

Either way, the [tag-version] must not already exist.  If it exist, notify the user and stop.
To determine if a tag already exists, you can use the command:
```bash
git tag -l [tag-version]
```
If this command returns the tag, it already exists.

## Ask the [message] to the user
Ask the user the message describing the tag to be created.

## Issue the git tag command
The bash command is:
```bash
git tag -a [tag-version] -m "[message]"
```

Print the command that you are about to issue, before executing it.

## Push the tag to the remote repository
```bash
git push --tags
```


