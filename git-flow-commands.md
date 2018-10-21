#create branch and change branch

git branch -b mobile

git checkout mobile

# check branch status and commit/adds
git status

git commit -a -m "commit text"

Git add *

#git push to server

git push --set-upstream origin mobile

#on github, click on branch and create pull request from branch
#on github accept pull request
#on github delete branch

#git comands to return to master and delete previous branch
git checkout master
git branch -d mobile



