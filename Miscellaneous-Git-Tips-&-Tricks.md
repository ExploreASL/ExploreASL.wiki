# ⭐ Git Tips-&-Tricks

## Search in Git like a pro
You can search in Git like a pro with one simple command. Better still, you can search in Git even if you aren't sure which commit—or even branch—you made your changes.

`git rev-list --all | xargs git grep -F ‘’`
For example, suppose you want to search for the string "font-size: 52 px;" in your repository:

`git rev-list –all | xargs git grep -F ‘font-size: 52 px;’`

## Show a document in a different branch
`git show main:README.md`

## Pruning
`git gc --prune=now --aggressive`

## Interactive rebasing

A nice tutorial about interactive rebasing can be found [on this website](https://opensource.com/article/20/4/git-rebase-i).
