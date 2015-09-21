* check status of the project   
`$ git status -s`

* add all the modified files   
`$ git add .`

* check the current branch   
`$ git branch`

* view all the existing branches   
`$ git branch -a`

* fetch all the existing remote branches   
`$ git fetch -all`

* create a local branch from the existing remote branch   
`$ git checkout -b <local-branch-name> origin/<remote-branch-name>`

    **Tips:** To create a local branch from remote branch, first, fetch all the branches from remote and then checkout the desired branch from remote

* perform commit   
`$ git commit -m "initial commit"`

* perform push [move data into remote branch]   
`$ git push origin <remote branch>`

* perform pull [get data from remote]   
`$ git pull origin <remote branch>`

* remove all the deleted files   
`$ git rm .`