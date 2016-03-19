# Cap 1 - Controle de Versão

Goal: Work with some versioning control
- Speaks a little bit about another versioning controls as Mercurial, CVS and SVN
- Speaks about the GitHub and BitBucket
- Speaks about build its own git server, using Gitorius for example.

## Git Commands

#### Creating a new repository

To create a new git repository we need to use the following command:

```bash
$ git init
```

A new empty repository will be created in **/.git/**. Create a new file called **file_name**.

#### Showing the state of files

To show which files we are working on, we must use the following:

```bash
$ git status
```

With this command, we will se that our file **file_name** never been commited before, so we need to add it to the staging area.
Criar um arquivo **file_name** no diretório. Isso faz com que o git não conheça esse arquivo, ou seja, ele está **untracked**. Precisamos adicioná-lo no **tracked files**. Podemos ver a situação do nosso repositório 

#### Adding files

```bash
$ git add file_name
```

We can add all new and untracked files as bulk action:

```bash
$ git add --all
```

With quotes, we can add all files in the directory and we can use a regex expression to choose which files:

```bash
$ git add "*.txt"
```

Agora o **file_name** é um **tracked file** e está na seção de **Changes to be commited**. Em seguida vamos commitar:

#### Commiting files

```bash
$ git commit -m "Minha msg de commit"
```

Podemos usar um atalho para adicionar os arquivos que estão na seção **Changed but not updated**:

```bash
$ git commit -a -m "Minha msg de commit"
```

Lembrando que o **-a** do comando acima **não adiciona** arquivos que estão **untracked**.

#### Reseting files

Sometimes we commited something wrong and we need to go back to the previous commit. We must use the following command:

```bash
$ git reset --hard version_hash
```

In this way, we will loose al changes that we commited. Exists another way to reset files, but keeping the changed file in the staged area, as follows:

```bash
$ git reset --soft version_hash
```

Or we can use the following command to go back to the previous commit in the file_name:

```bash
$ git reset HEAD file_name
```

Here, the **HEAD** command points to the last commit. Following this rule, we could point to the commit before the last one using **^**. Each **^** go back 1 commit. In the following example e go back 2 commits before the last one:

```bash
$ git reset --hard HEAD^^
```

How can we get the version hash? We must use the following command:

```bash
$ git log
```

We can use the following command to **unstage** the files

```bash
$ git rm --cached file.txt
```

Sometimes our mistake is before the commit. We must **checkout** our file using the following command:

```bash
$ git checkout file_name
```

Or we can type

```bash
$ git checkout -- file_name
```
We can use a regex to indicate the target files to do something. Next, we will checkout all the text files:

```bash
$ git checkout *.txt
```

**Exercise: 2.6**

### Git Advanced Commands

If we would like to change our commit message, we can use the **amend** operation as follows:

```bash
$ git commit --amend -m "My new commit message"
```

We can show the differences in **tracked** file using:

```bash
$ git diff file_name
```

#### Check remote repository

We must use the following command to show the remote repository

```bash
$ git remote -v
```

#### Git tags

To show all tags

```bash
$ git tag
```

To create a new tag

```bash
$ git tag -a "v1.0.3" -m "Release new version"
```

To push the tags

```bash
$ git push --tag
```

To checkout to a specific ta

```bash
$ git checkout "v1.3.2"
```

#### Git History

Showing history of commits

```bash
$ git log
```

Colorizing the log

```bash
$ git config --global color.ui true
```

Showing pretty log in one line

```bash
$ git log --pretty=oneline
```

Formatting a log output

```bash
$ git log --pretty=format:"%h %ad- %s [%an]"
```

Showing the git Patch, which you can show the file modification for each commit

```bash
$ git log --oneline -p
```

Showing a log stats, how many insertions and deletions were made in each modified file in each commit

```bash
$ git log --oneline --stat
```

Showing a log using dates

```bash
$ git log --since=1.hour.ago
```

```bash
$ git log --until=1.minute.ago
```

```bash
$ git log --since=1.week.ago --until=1.minute.ago
```

Limiting the number of logs being showing

```bash
$ git log --oneline -n 3 
```

Or we can use

```bash
$ git log --oneline --max-count 3
```

Pretty log 1

```bash
$ git log --graph --oneline --max-count 6
```

Pretty log 2

```bash
$ git log --graph --oneline --max-count 6 --decorate
```

Pretty log 3

```bash
$ git log --graph --oneline --max-count 6 --decorate --abbrev-commit
```

#### Git Diff

Showing a difference between the file that is on tracked area (not staged for commit) and last the commit

```bash
$ git diff
```

We can show the difference between the changes on the file and some last commit as follows:

To compare with the last commit:

```bash
$ git diff HEAD
```

To compare with the second last commit:

```bash
$ git diff HEAD^
```

To compare with the third last commit:

```bash
$ git diff HEAD^^
```

Or we can use the **~** to indicate which commit we would like to use as follows:

To compare with 5 commits ago:

```bash
$ git diff HEAD~5
```

To compare two commits using HEAD pointer

```bash
$ git diff HEAD..HEAD^
```

To compare two commits using SHA hash

```bash
$ git diff a1c005b..2bfdbe5
```

To compare two branchs

```bash
$ git diff master another-branch
```

Time-based diff

```bash
$ git diff --since=1.week.ago --until=1.minute.ago
```

#### Git Blame

Who made them?

```bash
$ git blame index.html --date short
```

#### Excluding files

We can put experimental files into **.git/info/exclude** directory to not commit them. It's different from .gitignore because


#### Removing files

```bash
$ git rm file
```

Untracking files

```bash
$ git rm --cached development.log
```

#### Creating some alias

```bash
$ git config --global alias.st status
```

```bash
$ git config --global alias.ci commit 
```

```bash
$ git config --global alias.br branch
```

#### Git config

To configure the user email just for this repo, we must use:

```bash
$ git config user.email alexandre.gama@elo7.com
```

To configure the user email for all repo, we must use

```bash
$ git config --global user.email alexandre.gama@elo7.com
```

#### Git Rebase

We must change out branch to our **feature-branch**

```bash
$ git checkout feature-branch
```

And then rebase our **feature-branch** relative to the **master** branch

```bash
$ git rebase master
```

What it we need to alter commits in the **same** branch?

```bash
$ git rebase -i HEAD~3
```

Note that we used the **-i** options, which means we will use the interactive mode


We can try to rebase with the current commit, but we don't have any changes with it.

```bash
$ git rebase -i HEAD
```

We are in the current commit, knowing as HEAD, so we don't have nothing to do in the rebase.

To rebase with the parent of HEAD, just use

```bash
$ git rebase -i HEAD^
```

#### Git Stash

To save a changes in a temporary area, we must use **stash** command

```bash
$ git stash save
```

The above command will save the changes in the **stashed area**. We can list all stashed changes as follows:

```bash
$ git stash list
```

Will show something as

```bash
$ stash@{0}: WIP on feature: bcbf2b6 New modification in the file
```

We can stash more than once and pick up the stashed file that we need.
Next are the stashed area with all stashed changes

```bash
$ stash@{0}: WIP on feature: bcbf2b6 New change
$ stash@{1}: WIP on feature: bcbf2b6 New change
$ stash@{2}: WIP on feature: bcbf2b6 New change
```

To pick up specific stash we must use the following command:

```bash
$ git stash apply stash@{1}
```

To pick up the last stashed file, we must use

```bash
$ git stash apply
```

To drop stashed files, we can use

```bash
$ git stash drop
```

*Shortcuts*

```bash
$ git stash -> git stash save
```

```bash
$ git stash apply -> git stash apply stash@{0}
```

```bash
$ git stash drop -> git stash drop stash@{0}
```

```bash
$ git stash pop -> git stash apply / git stash drop
```

**Keep Index**

We may want to just stash files in the **unstaged area** and commit the files in the **staged area**

We if use **git stash save**, all changes will be stashed in the **stashed area**

```bash
$ git status
```

Will show us:

```bash
On branch feature
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   meu-arquivo.txt

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   arquivo.txt
```

And if we stash, with the command ```bash $ git stash save``` we will receive the following:

```bash
Saved working directory and index state WIP on feature: bcbf2b6 Novo text no novo arquivo
HEAD is now at bcbf2b6 Novo text no novo arquivo
```

But if we run the **git status** again, the console will show up the following:

```bash
On branch feature
nothing to commit, working directory clean
```

That happens because the stash command will stash all changes, including changes in the staged area to be commited. But we can prevent to stash changes in the staged area using **keep-index** option as follows:

```bash
$ git stash save --keep-index
```

**Including untracked files**

```bash
$ git stash save --include-untracked
```

When you have more than one stash, it's hard to tell them apart. We can use commands that we had used in **git log** command as follows:

```bash
$ git stash list --stat
```

Or

```bash
$ git stash list --oneline
```

or 

Or

```bash
$ git stash list --pretty=format:"[%h] - [%an] - %s"
```

#### Tools

**Git Tower for Mac**: https://www.git-tower.com/