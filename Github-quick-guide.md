**Quick way to use GitHub:** 

1. Open terminal command. Navigate to the location you want your copy of the repository. (/Desktop, /Downloads, /Documents etc.)
- ex: [**cd /Desktop**]
2. Use command: [**git clone repository_URL**] to clone the repository to your cpu, you'll then see all the stuff we pushed in there on your local copy. It'll ask for your creds, which will be your GitHub creds.
- ex: [**git clone https://github.com/Dbald/group_5_repo.git**] <-- that is the actual URL so u can copy and paste that command.
- Now that the repository is in your destined folder. Open it, do whatever you want. When finished, go back to terminal
3. Use command: [**git status**] You will see the files you modified in red. Now you want to add the modified files in to be committed called staging.
4. Use command: [**git add .**] Period means add all modified files or use [**git add fileName**] for individual files. After it's added, you want to commit it.
5. Use command: [**git commit -m "a quick message detailing your updates"**] need to be in quotes, -m means passing in a message. After you committed, you want to push the commit into the repository on github
Use command: [**git push**]

**Pushing new updates:**
When you want to make updates later, you always want to do [**git pull**] to pull the latest changes from GitHub repository because there could have been changes made by others, so you'll always want to update your local copy with the latest changes before modifying and pushing it back in. Otherwise, it can cause a conflict of you trying to modify a outdated file into the repo. # # 