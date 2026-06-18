# What is Git?
- Git is a Distributed Version Control System
- Version Control System means having different points of the same software and the ability to jump to different point of time of software
- Types of VCS
    1. Local VCS
    2. Centralised VCS
    3. Distributed VCS
- Git started in 2005 after bitkeeper lost its relevance because of its easy of use, better features.

## Git Architecture
1. Working Directory
2. Staging Area
    - They together make the git
3. Commit History (objects)
4. Remote Repository
    - This is for collaboration with teams, this can be bitbucket, github, etc

## Git Commands
1. git init (git init -b main: to have initial branch as main and not master)
2. git status
3. git add 
4. git log
5. git commit -m <title> <description>
```git
[main (root-commit) 8f223c9] Initial Commit
 2 files changed, 21 insertions(+)
 create mode 100644 README.md
```
- 8f223c9 is a checksum made using SHA-1 algorithm to monitor changes

- --amend (allows you to modify and add changes to the most recent commit)
```git
git commit --amend
```
- git commit -a -m "" (Skips staging area to directly commit)

6. git diff

### Git Commit
#### Types
1. feat: Commits, which adds a new feature
2. fix: Commits, that fixes a bug
3. refactor: refactored code that neither fixes a bug nor adds a feature but rewrites/restructures your code.
4. chore : Changes that do not relate to a fix or feature and don’t modify src or test files basically miscellaneous commits (for example, updating dependencies or modifying .gitignore file)
5. perf : Commits are special refactor commits, geared towards improving performance.
6. ci : Continuous integration related.
7. ops : Commits, that affect operational components like infrastructure, deployment, backup , recovery …
8. build : Changes that affect the build system build tool, ci pipeline, dependencies, project version, …
9. docs : Commits, that affect documentation, such as the README.
10. style : changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, etc.
11. revert: reverts a previous commit.
test:commits that add missing tests or correct existing tests

#### Rules
- Limit the subject line to 50 characters
- Capitalize the subject/description line
- Do not end the subject line with a period
- Separate the subject from the body with a blank line
- Wrap the body at 72 characters
- Use the body to explain what and why
- Use the imperative mood in the subject line let it seem like you’re giving a command eg “feat: Add unit tests for user authentication”. Using the imperative mood in commit messages makes them more consistent and commands-like, which is helpful in understanding the actions taken.



