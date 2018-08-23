Based on [Readme](https://github.com/chainmaporg/cmp) to get the info for the env build.
Steps for github (sample command):

1. Get source - git clone chainmap project

   > git clone https://github.com/chainmaporg/cmp

2. Check the latest from master

   > git pull origin master

3. Create a new branch

   > git checkout -b some-branch-name

4. Check the branch

   > git status (check the status of the branch)

   > git branch (know which is your current branch)

5. Check in code

   > git add <something>...

   > git commit -m "comments"

6. Push the code into remote - careful, NEVER do "git push origin master" directly, use a branch and PR to do
   
   > git push origin some-branch-name
   
7. In the github web UI, create PR
   
   Assign the PR to a person to review

8. The code is merged into the master by the code reviewer

9. Do a local build to test
   
   >git pull origin master
   
   >sh startNode.sh
   
   test....

10. Close the gitgub issue which is associated with the PR.

   
Congrats you have achieved one milestone!



   