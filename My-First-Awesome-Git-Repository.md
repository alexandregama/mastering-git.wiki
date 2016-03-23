# My first awesome Git Repository

Now that we have our Git Environment installed, let's get started creating our first Git Repository and take care of our project. Our project will be called "Project"

Curious about what will happen next? Take a look of the awesome things that we will make:

- We will create our awesome project

- We will create our first Git Repository

- We will add some nice files to project

- We will warn Git about our nice files

- We are not so perfect. So, we will make some mistakes and we will need to warn Git about that :(

### Creating our first repository

First of all, we will create our new project, called **petshop**. In the terminal of your choice (I love iTerm!), you can type the following command to create a new folder called **petshop** and go inside of it:

```bash
$ mkdir petshop && cd petshop
```

Nice! Now we have a new petshop project \o/. At this moment, Git are crazy to know about it. Let's do it and let git know about our big awesome project. Next, we will initialize a new **Git Repository** by typing the following command:

```bash
$ git init
```

I don't know which folder path you are using, but you will get something as:

```bash
$ Initialized empty Git repository in /Users/alexandregama/Developer/Java/workspace/petshop/.git/
```

Great! Now Git nows about our great plans! 
That command above creates a new hidden folder named **.git**. You can see that typing the following:

```bash
$ ls -la
total 0
drwxr-xr-x    3 alexandregama  staff   102 Mar 22 22:18 .
drwxr-xr-x  131 alexandregama  staff  4454 Mar 22 22:15 ..
drwxr-xr-x   10 alexandregama  staff   340 Mar 22 22:18 .git
```

Note the hidden folder **.git**. This folder will be used by Git to configure some nice features. Ok, don't panic, we will see that soon :)

Now that Git knows about us, let's create some files to petshop project. In the next commands we'll create 2 files with some texts inside them.

First, we must create a cat-names.txt file to input nice cat names to petshop.

```bash
$ echo "Bella, Tigger, Chloe, Shadow" >> cat-names.txt
```

Second, we must create a dog-names.txt to input nice dog names to petshop

```bash
$ echo "Max, Charlie, Buddy" >> dog-names.html
```

Great! Now we can ask git about how Git seems our files. We must see the **status** of the new files for Git. 
Status? Hmm, try to type:

```bash
$ git status

On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	cat-names.txt
	dog-names.html

nothing added to commit but untracked files present (use "git add" to track)
```

Uow! Note that Git can see the cute cat and dog names. But wait! They all are in the **Untracked files**. What it means?
It means that Git can't track files changes. We must talk to Git start to track our files. To do that, just type the following:

```bash
$ git add cat-names.txt
```

Ok, we like dog also:

```bash
$ git add dog-names.html
```

Note that we might ask Git for status of files. Try again:

```bash
$ git status

On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   cat-names.txt
	new file:   dog-names.html
```

Awesome! Git now knows about project files and can tracks all file changes!
Before we go away, let's dive deep about **git add** command.

#### Git add using regex

Sometimes we have a lot of files that need to be added, but we might want to add just a **txt** files for example. To try the next examples, you can rollback your decision to added the files in the **tracked area**. Just type the following command:

```bash
$ git reset cat-names.txt
```

And

```bash
$ git reset dog-names.txt
```

Don't panic again! We will see a lot about **git reset** command. For now, accept that we used that command to remove our files from the **tracking area** into **Untracked files** just to be able to write each example below.

Now we will add just **txt** files. To do that, we can type the following command:

```bash
$ git add *.txt
```

Note that the **\*** symbol will works as regex expression, which means that any file ending with **.txt** extension will be added.

#### Git add in interactive mode

Sometimes we might be organized with files that we need to add to staged area. We can use an interactive mode to add files or to do other nice git operations!

Remember to reset your files again, to be able to test this example. 
Just type the following command:

```bash
$ git add -i

*** Commands ***
  1: status	  2: update	  3: revert	  4: add untracked
  5: patch	  6: diff	  7: quit	  8: help
What now>
```

Note the new git options. Each number is following by its operation and we can choose them. Ir our case, we need to **add untracked files**. Ok, it's easy to see which command we will use:

Just type the number **4** in the **What now>** line:

```bash
What now> 4
  1: cat-names.txt
  2: dog-names.html
Add untracked>>
```

Git shows us all untracked files and its respectively operation number. Just type **1** or the letter **cc** to choose the cat-names.txt file.

```bash
Add untracked>> c
* 1: cat-names.txt
  2: dog-names.html
Add untracked>>
```

Now we have a **\*** symbol indicating which file will be staged.






