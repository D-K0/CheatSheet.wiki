## Cheat sheet for GitHub:


* `git --help` : git "helper"
  *  `git help <command>` or `git help <concept>` - to read about a specific subcommand or concept in documentation.

* `git status` : show what files were changed and are not tracked by Git.

* `dir` (Windows), `ls` (MAC) : list of folders

* `cd "{your project}"` : transfer current location to {your project}

  * `cd\` : takes you to the top directory (AKA- `C:\>`)

  * `cd..` takes you one folder up

  * `cd directory`, `cd next/specific-directory`, `cd C:\Users\specific-directory` takes you to a specific directory


---
---

How to stat new project:


1.0 Creat folder for project 

2.0 Open GitBush on the folder through right clicking

3.0 `Git init` : initilaizes new GIT reposiory
* `git init -b main` : initilaizes with "main" as branch
* `git branch -M main` :  rename branch "master" to "main"

<table> <tr> <td>
  
  During the first use with GitBush: 
 * `git config --global user.name "[name]"` : add user name for all local repositories
 * `git config --global user.email "[email address]"` : add email for all local repositories
  
</td> </tr> </table>

4.0 Create file in the project folder (for example IntelIJ java file)

5.0 `git add .` : adds all files into GIT
* `git add <files>` : adds specific files into GIT

6.0 `git commit -m '{commit message}'` - save the changes to the project history with 

------ 

7.0 open GitHub project

8.0 left click on the the green "code" button 
* copy the repository URL

9.0 `git clone <url>` : clones GitHub repository to local environment

10.0 `git clone -b <branch> <remote_repo>` clones a specific branch to local repo 
