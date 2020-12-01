# The Basic 'Get to knows'
## What is Github anyways?
Github, and its partner Git, are version control and code sharing tools. In a very boiled down sense, it is the same as Google Drive where files are uploaded to 'the cloud' and can then be accessed anywhere.
## So why should I use Github?
Many companies and universities do, so learning it now gives you an extra bit on your CV that others don't have. But in terms of practicality, its designed around programs and programmers. Many systems and algorithms in Github are there to help, like being able to make branches or comment on issues directly rather than in a separate Google Doc. When you Github ideally, EVERYTHING will be in Github.
## 'Its partner Git'? What's the difference?
Github is the website you are looking at right now. You cannot directly upload files into Github, but comments can be made relating to the various trails and tribulations of programming, like documenting issues and testing. When you go to code, this website should always be open and ready. Git is a program that controls versions in your program. Added in a new function? Git can file away a new version with comments you make. As well as being version control, it will upload ALL versions of your program onto Github. Think of git as the crafting table that edits your stuff, and Github your double chest that stores what you have crafted.
# Set up your Github page
## Your Github account
When you open [github](https://github.com), the first thing you should see is this 

![](https://i.imgur.com/xwftDF4.png)

Choose your favourite username, password, but use your school email
Verify your a human, you are human... right? and go through the survey. Once you activate your email, you have access to Github!
## Making a repository
A repository (repo) is what holds all of your work. Your program, documentation, testing will all be in here. Your repository is your project. If Mr. Walker has added you to the [OTCDT Github Page](https://github.com/OTCDT), then a repository should be automatically created for you whenever he makes a new assignment. This is the repository that your work should be on. To get this repository onto your computer, you'll need to use Git.

Right click wherever you want your repository folder in. It will automatically create a folder with the repository name so avoid (myrepo/myrepo) instead make a folder (DISC) and in that folder right click. Now look for Git Bash here:

![](https://i.imgur.com/EC2HVdH.png)

This will open a terminal (the same as CMD) already running git. Now find your Repo link located here:

![](https://i.imgur.com/Wtqbun5.png)

And copy paste that into this command

`git clone [INSERT LINK HERE]`

You, probably: "Oh no! ctrl + v doesn't work!"

Me, definitely: "That's because its in the cmd, traditional shortcuts do now work. Copy (ctrl + ins) and Paste (shift + ins) have changed commands"

Hit enter and suddenly a folder with your repo name will appear.

## Your first commit
An icon of any professional code is the read me. So our first step will be just that, make and commit a read me.

Now unless I am remembering wrong, there currently will be now files other than the .git folder inside your repo. Simply create a `readme.md` file in and suddenly you have a read me! If there already is one there than just use that don't make a new one We use .md to denote Markdown code, which is not really code. It adds headers, bold, italics, and images into a text file to make your text look nicer, this wiki is written in Markdown. Open readme.md in your preferred text editor, notepad works fine but I recommend a high power editor like [Visual Studio Code](https://visualstudio.microsoft.com/downloads/) because this works with all sorts of programming languages. For this wiki, Visual Studio Code will be used. Now, write anything! You can use my readme as a basis or follow [Github's own guide](https://guides.github.com/features/wikis/#Formatting-a-readme). For my code I had copy pasted my project proposal into the read me.

For Markdown notation see https://www.markdownguide.org/basic-syntax, or search it yourself! All of Github's text editors are in Markdown.

Now that you've written whatever you have, its time to commit. No, not what your thinking. A commit is how each version is stored. Git will also push files saved on commits to the cloud not whatever is currently in your folder. To commit, open Git Bash inside your repo folder. The yellow text should look like (yadayada/DISC/myrepo). Now the command `git commit -m "[Your message here]" will preform a commit. Any message can be entered, but keep it short as this will show as single lines in Github.

![](https://i.imgur.com/9qhM14Q.png)

Execute the command and you'll have your first commit, congrats... if there were no errors. Get used to this! A lot of things you do might not be exactly what Git wants, so be persistent and do what it wants, connecting your account.

![](https://i.imgur.com/xd7Jtvn.png)

If you have set to a school account, it may automatically connect, but if not then follow what git says. git commit again and you'll realise another error, no files were added to commit.

![](https://imgur.com/X1o0OXe.png)

Added files individually can be pretty monotonous, so shortcuts like `git add .` will add all files. Using tab will auto-complete half typed files, for example jett + 'tab' can complete the file name to 'jettjowjowski.py'. Once you have added the files you want to be updated, send a commit again (hit arrow key up a few times) and now congrats! That's your first commit.

You may realise that Github will not recognise your commit. This is because your local repo has not been pushed to the remote. The next command to use then is `git push origin master`

You will be prompted with a log in screen, log in with your school email and you'll be pushing to your repo.

Now you know the very basics of how to use Git and Github. Always push your commits at the end of a period or coding session. It hurts when you forget.

# Branches
![](https://www.nobledesktop.com/image/gitresources/git-branches-merge.png)

Branches are the go to method for testing new methods and options. The important part of this is that your main code will always be intact and you can go back to it. Say you want to develop a Graphical User Interface, you make a branch and develop. The main branch (typically called master) remains intact and you can go back to it if your GUI stops working or you want to develop a new feature. Branches are easy to make and best down locally and pushed to the remote.

The command `git branch [BRANCH NAME]` will create a new branch. To switch to that branch, `git checkout [BRANCH NAME]` will do so. When you push a new branch, a new branch is created on the remote. This is why I recommend local creation, otherwise you may have branch testing_stuff and testing-stuff for which one is empty.

Now that you know branches, never commit to master branch. This is like working on house electricity with the power on, save yourself the trouble.

## Pull requests
Once you have completed a feature, you can use a pull request to add it back to master, or another branch. This is best done inside Github through the pull request tab, and creating a new pull request. You can make comments on what the pull request does, what feature it adds and such. When it is reviewed by you or another person, it will be approved and the code will merge with the branches. This is done in a way that creates a mixture of the two with the changes of each, so if another pull request comes in based on an old master branch, it will still work.

## Working from home
So my repo is online and I pushed everything from school onto it, now how can I get to at home? This is easy, because you've done it before! Simply clone the repo like when you made in on the school computers and it'll be right there. Do your work and push to the repo. When you already have the repo, use `git pull remote [BRANCH NAME]` to pull back the branches you had. `.` will also work here.

#### I've messed around with Git before, and now I'm stuck in that old account, how can I get out of it?
I realised I had this error when making the first commit, username2 could not commit to username1's repo; even thought the username was username1. This is because Windows has saved your sign in. Search for credential manager -> Windows Credentials -> Github -> Remove

![](https://i.imgur.com/ZiOBtie.png)

Now you have the fundamentals of git! If you have anymore questions feel free to email me or ask the internet.