Welcome to the ACE wiki!

Note to self - if you go way wrong - here is how to get back.

http://stackoverflow.com/questions/9646167/clean-up-a-fork-and-restart-it-from-the-upstream

Normal merge - resync with upstream/ master
https://help.github.com/articles/syncing-a-fork/


git remote add upstream https://github.com/ACEmulator/ACE.git

git fetch upstream

git checkout master

-- git reset --hard upstream/master   -- use this is you are fubar

git merge upstream/master

git push origin master --force 

![](https://i.stack.imgur.com/LtFGa.png)

How to resolve merge confilicts:
[Resolve Conflicts ](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/)