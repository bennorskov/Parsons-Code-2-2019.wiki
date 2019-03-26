So you have this repository thing, and you're not quite sure what to do with it? Don't worry! It's confusing! Let's start with some basic stuff.

# Git Commands
## tl:dr of below:
1. **git status** Where am I and what am I doing?
2. **git pull** Download changes from a server
3. **git add -A** Stage all changes to be committed
4. **git commit -m "a commit message"** Commit your changes
5. **git push** Put your changes on the server

You can get the git documentation for every command by typing `git --help` or `git add --help`. Exit the documentation by typing control + z.
## You made some changes, and want to commit them
If you navigate to the base repository of your git folder (see "cd" and "ls" below) you can see what the status is by typing:

    git status

The window may say something like:

    On branch master 
    Untracked files:
    (use "git add <file>..." to include in what will be committed)
    Week 4/Quiz/
    nothing added to commit but untracked files present (use "git add" to track)

Add your files by typing:

    git add -A

After adding your files, commit them by typing:

    git commit -m "A message about this commit"

And the computer will spit out a message about how many changes you made:

    [master 2b8f848] A message about this commit
      1 file changed, 1 insertion(+)

Add your changes to the online repository by typing:

    git push

And the computer will say something like:

    Counting objects: 14, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (6/6), done.
    Writing objects: 100% (8/8), 751 bytes, done.
    Total 8 (delta 1), reused 0 (delta 0)
    remote: Resolving deltas: 100% (1/1), done.
    To https://github.com/name/code2.git
      841bc24..16a587f  master -> master

# How to Git Together
When working on your own repo, it's easy to not mess it up. When working with others, it's more difficult as you have to account for other people's work as well. 

## tl:dr of below:
1. Pull
2. Open files, do work, save
3. Add and Commit
4. Pull again (just in case)
  * If a Merge happens, Commit and push
5. Push

## Before You Open Processing:
Pull other changes by navigating to your repository folder and typing `git pull`
## Do Work
Make Changes and Save your file

## Commit your Changes Locally
    git add -A
    git commit -m "A message about what changes you made"

## Pull Down Any Other Changes
Someone else might have made changes while you were working. Pull theirs down first before recommitting by typing `git pull`

## Merge (usually happens automatically)
If the merge didn't happen automatically, git will tell you which files have been changed. Look for the `<<<<<<` and `=========` to see what changes you have to commit

Edit that file, save it, then recommit it. `git add -A` then `git commit -m "post merge message" `

## Push!
After pulling someone else's code, committing any merges, then you want to add your changes to the server again. Type `git push` and it should upload your changes for your teammates. 

# Basic Command Line Stuff
These aren't git specific, but just work in a command line to get around:
## cd: Change Directory. Used to navigate folders
If you'd like to open the folder called "Code 2" you would have to type:

    cd Code\ 2

If you would like to move up one level of folders, you would type:

    cd ..

If you would like to open the "processing" folder inside your "work" directory, you would type

    cd work/processing
## ls: list the contents of the current folder
ls gives you a list of anything in a folder. Directories are not given a file extension, but everything else is. If you're looking at a folder of images, it would probably look something like:

    ls
      cutecat1.gif cutecat2.gif Dogs

"Dogs" is another folder, you could open it by saying "cd Dogs." "cutecat1.gif" is an image. .gif is the type of file it is. Folders have no file type. 
