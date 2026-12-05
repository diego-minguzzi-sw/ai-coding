---
name: git-tag-add
description: Use it to create a git annotated tag 
---

This skill adds a git annotated tag locally, if the steps complete successfully it pushes all local tags to the remote repo.
The needed parameters are:

  - [tag-version] using semantic versioning vx.y.z
  - [message] a description of the tag


The steps are:

- list the existing tags
- propose a new tag version to the user
- ask the [message] to the user
- issue the git tag command
- push the tag to the remote reposiory


Detailed steps:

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
    ```bash git for-each-ref --sort=-creatordate --format='%(refname:short)' refs/tags | head -n1 ```  
  compose [tag-version], as the [tag-version] of the latest tag, increasing the revision number.
  For example if the latest tag is v4.9.21, then [tag-version] = v4.9.22 , if it does not exist.
  If the latest tag has a different format than vx.y.z, then print the latest tag and ask the user the [tag-version] to use.
  
## Ask the [message] to the user
Ask the user the message describing the tag to be created.
  
## Issue the git tag command
The bash command is:
```bash
git tag -a [tag-version] -m "[message]"
```

Print the command that you are about to issue, before executing it.

## Push the tag to the remote reposiory
```bash
git push
```


