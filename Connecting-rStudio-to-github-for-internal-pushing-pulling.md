Hi all,
For some reason I was having problems with this yesterday trying to connect rStudio to a github repo for some of my personal data, so I figured I would post how I fixed it, in case others were having the same problem.

**Problem:** 
I want to commit and push from the 'git' tab in rStudio, but the push and pull buttons are greyed out.

**Solution:** <br>
1) Assuming you clicked "create git repository" when you made your r project, go to github.com and make a new repo, and call it whatever works best for you. <br>
2) After creating the repo, github sends you to a page with 3 options: follow the instructions for "push an existing repo from the command line" <br>
3) Open your terminal/command line, and navigate to your rStudio project folder.
-for me, my command line defaults to C:/Users/Nick/Documents/GitHub.  It might put you somewhere else...on windows, change your directory by typing "**cd**" and then the location.  I put my folder into the GitHub folder, so I have to navigate one directory further in... cd C:/Users/Nick/Documents/GitHub/wram_working_memory. <br>
4) Once you're in your project directory, type this into the command line:

**git remote add origin _the link from github page after making the repo_** (((looks like git@github.com:YOURGITHUBNAME/YOURNEWREPONAME.git))) <br>
**git push -u origin master**

After that, close and reopen rStudio, and you should now be able to push and pull directly from your project.
I hope that makes sense!  Feel free to edit for clarity and correctness.

Best, <br>
Nick
<br>
<br>
<br>
Reference - I followed this guide to solve my problem, all credit goes to them! <br>
http://jeromyanglim.tumblr.com/post/63159223332/how-to-push-existing-git-rstudio-repository-to