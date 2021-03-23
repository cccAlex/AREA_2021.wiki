> A Git Workflow is a recipe or recommendation for how to use Git to accomplish work in a consistent and productive manner. Git workflows encourage users to leverage Git effectively and consistently.

<p align="center"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Git-logo.svg/1280px-Git-logo.svg.png" width="10%" height="10%"/></p>

> In this document, we will share with you how we work with git.

# Conventional Commits

`[ADD]` adding a new feature or a file

`[DEL]` deleting a feature or a file ( i.e deleting package.lock, ... )

`[FIX]` fix a feature or a file ( i.e bad tabulations, missing parameter, ... )

`[UPDATE]` updating features or file

`[MERGE]/Merge` merge two branches, if merged from github it'll use `Merge` automatically 

# Branches per features
> Each time we plan to add a feature (discussed beforehand), we create tickets on the AREA Trello, and when implementing a new feature create a branch name with the name inside the square brackets of the trello card.

>Example:
<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110042784-92dbe780-7d46-11eb-8712-11856aa2736f.png"/></p>

> New feature called **writing documentation**

<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110042999-e9e1bc80-7d46-11eb-82b3-fec82eb2122a.png"/></p>

> Create new branch TEST-0 and you can start implementing the new feature

> Here's some branches that we currently have

<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110044388-5493f780-7d49-11eb-9695-f0aee7818e8c.png"/></p>

# Pull requests / Merges

> When you finish implementing a new feature, you can create a pull request to merge your work to the `dev` branch

## How do you create a pull request?

<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110043442-b3f10800-7d47-11eb-96b2-a03a04273e3b.png"/></p>

> Go to the **Pull requests** tab

<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110043798-590be080-7d48-11eb-8864-7ec56208cd01.png"/></p>

> Click New pull request

<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110043921-8d7f9c80-7d48-11eb-9337-72223ddbfaeb.png"/></p>

> Select the branch you want to merge to `dev`
<p align="center"><img src="https://user-images.githubusercontent.com/71386489/110044126-e3ecdb00-7d48-11eb-8738-68e6ed8db57d.png"/></p>

> Write a quick description of the feature(s) you implemented and dont forget to add a reviewer on the right side.

> Once reviewed and approved, your feature will be merged to the `dev` branch & the trello card associated to the feature will be moved from `Under Review` to `Done`!
