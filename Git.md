Git Bash on Windows helps with multiple file changes and upload at the same time and there is no quantity or size limit like when uploading manually in Github.

* Download at https://git-scm.com/downloads

Set git name

`git config --global user.name "First Last"`

Verify with

`git config user.name`

Set email

`git config --global user.email blah@blah.com `

Verify with

`git config user.email`

#### Clone Github repo to local machine

`git clone https://github.com/<github-username>/repo-name.git`

Go into a folder

`cd folder-name`

List files in folder

`ls`

After working on and modifying files in local machine, verify changes with

`git status`

#### Stage changes

`git add file1 file2`

* [other git add varieties](https://stackoverflow.com/questions/572549/difference-between-git-add-a-and-git-add)

Verify that the chosen files have been staged

`git status`

#### Commit changes

`git commit -m "message about changes made"`

Verify commit

`git status`

#### Push to online Github repo

`git push origin <branch-name>`