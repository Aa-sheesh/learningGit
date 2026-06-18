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
3. Remote Repository
    - This is for collaboration with teams, this can be bitbucket, github, etc

## Git Commands
1. git init (git init -b main: to have initial branch as main and not master)
2. git status
3. git add 
4. git log
5. git commit -m ""
```git
[main (root-commit) 8f223c9] Initial Commit
 2 files changed, 21 insertions(+)
 create mode 100644 README.md
```
- 8f223c9 is a checksum made using SHA-1 algorithm to monitor changes

