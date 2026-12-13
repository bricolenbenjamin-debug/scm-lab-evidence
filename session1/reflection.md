Q1: Commit history is important because if something breaks later on I can look back through that history to find the exact update that caused the issue and undo it safely. For example, if my session1 files suddenly had a broken link or formatting error, I could check my earlier commits like add session 1 note to see where things went wrong.

Q2: Git is the tool installed on my computer that tracks file changes and saves my commit history locally. GitHub is the online website that hosts those Git repositories in the cloud so I can back them up and share them. For example, I used Git on my laptop to save my progress, while GitHub stored the online copies of both my GitHub Skills exercise repository and scm-lab-evidence.

Q3: Working on a separate branch keeps new edits away from the main branch, which reduces the risk of accidentally breaking working code. Opening a pull request gives me a chance to double-check my changes and catch mistakes before merging them in. In the GitHub Skills exercise, this setup made sure my updates were tested and ready before touching main

Q4: Commands like git add, git commit, and git checkout only changed things locally on my computer. On the other hand, git push uploaded my local commits to the cloud, which updated my repository on GitHub. Merging the pull request on the website also changed GitHub directly until I ran git pull to sync those updates back to my laptop.

Repository: A project folder that stores all my files along with their complete version history. 
Working tree (working directory): The active project folder on my computer where I currently see, create, and edit files.
Staging area (index): A temporary holding list where I gather the specific file changes I want to include in my next commit.
Commit: A saved snapshot of my project at a specific point in time, recorded with a message, author, and timestamp. 
Branch: A separate line of development that lets me work on new changes safely without affecting the main project. 
Merge: The process of combining changes from one branch into another branch. 
Remote: A version of my repository hosted on another server, such as `origin` on GitHub. 
Push / Pull / Clone: Push uploads my local commits to a remote repository, pull downloads and merges remote changes to my computer, and clone copies an existing remote repository onto my machine for the first time. 
