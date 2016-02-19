Move your task to progress <https://tree.taiga.io/project/kunalmawade-learn247>

Create feature branch from master with format like {Task-Number}-{branch-name-in-upto-6-words}
e.g. git checkout -b 12-create-course-model

When task is completed pull master branch. This syncs remote master branch with local master.

Merge master branch to feature branch. Resolve conflicts if there are any.

Squash the feature branch to master

$ git merge --squash 12-create-course-model

$ git commit -m '12-Create-Course-Model'

This makes only one commit per task to master branch. It helps to keep master branch clean.

Move your task to test


