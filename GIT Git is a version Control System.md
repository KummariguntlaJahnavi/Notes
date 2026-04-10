GIT: Git is a version Control System.

It helps to track all our code, collaborates with others and also manage different versions of our project.



GIT(VERSION CONTROL SYSTEM)---SET OF RULES, ARCHITECTURE DESIGN,BRANCHES INSIDE IT.USING THIS SET OF RUES, DIFFERENT COMPANIES DESIGNED DIFFERENT WEB/remote/cloud BASED VERSION CONTROL SYSTEM TOOLS LIKE GITHUB, GITLAB,BIGBUCKET,AZURE REPOSITORIES







I want to save my project in the cloud. For that I saved my code/files to the local git and then push to the cloud git repository.



1.First I create one repository '' in cloud git.

2.Then I will open my cmd from the path which I want to push to the cloud repository.

&#x09;For example I have ,my code/files at E:\\Notes>

&#x09;So, I open my cmd from the above path

From there I will open vscode terminal with the command "code ."



We can do git actions through cmd as well but using vscode we can have clear interface for each action. we can do code changes in the vscode and push to cloud repository from there itself.

Easy navigation.







3\. We use the following commands to save the code/files in the cloud repository, for the first time in the following order:

git init

git add README.md

git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/KummariguntlaJahnavi/Testing.git

git push -u origin main





**git init :**

From the above command, git - It first checks whether git installed in the local system, whether the system contains the required packages installed.

If yes then git init - intiates the tracking between the local repository and code/files present in our choosen path (E:\\Notes>) by creating .git file inside the path E:\\Notes>  

.git file contains all the code/files and all the history related to the files we commit to the local repository. It also contains branch info related to the local repository.





**git add README.md  :**

git add <filename> --> adds specific file to the local git means it sends specific file from working directory to staging area

git add .  --> This adds all the files present working directory to the staging area. 



Using the above command, we will send the required files from working directory to staging area.



**git commit -m "first commit" :**

The above command moves all the files present in staging area to local git repository.



**git branch -M main**

It will rename the branch with name main.

if there is already branch with name main, then it will overwritethe existing **main** branch.
Already exists → main

Current branch → renamed to main (old main replaced)

| Command | Behavior                      |

| ------- | ----------------------------- |

| `-m`    | Safe rename (fails if exists) |

| `-M`    | Force rename (overwrites)     |



Use -M only when:

Initial setup (master → main)

Avoid in team projects (can overwrite work).

&#x20;

**git remote add origin https://github.com/KummariguntlaJahnavi/Testing.git  :**
Connects your local repository to a remote repository (GitHub)

remote → external repo (GitHub)

add → adding a connection

origin → name given to remote (default convention)

URL → GitHub repo link

Git stores this mapping in .git/config



**git push -u origin main  :**



pushes code and sets tracking between local and remote branch



\-u = set upstream (tracking)



After this:

Local main ↔ origin/main
It creates connection.





**CLONE:**



Case 1: Clone from specific branch

git clone -b <branch name> <repo url> 



Case 2: Clone repository

git clone <repo url>



**CHECKOUT**



git checkout <branch name>  (when we want to change the branch from current branch to another existing branch, then this command checkouts from the current branch and changes to the mentioned branch if that branch already exists)



git checkout -b <new branch name> (when we want to change the branch to the new branch or the branch which doesn't exists yet, then this command checkouts from the current branch and it creates a new branch with mentioned name and change to that new branch)





**git pull** - combination of git fetch and git merge



**git fetch** -- code comes from cloud repo to local repo



**git merge** -- between local repo and working directory





when we want to send code from working directory to cloud repository, we follow this process:



WD---> staging area -->local repo--->cloud repo





when  we want to get code from cloud to WD--git pull : 



git pull = git fetch + git merge

So actual flow:

1\. git fetch  → Cloud → Local Repo (.git)

2\. git merge  → Local Repo → Working Directory


\[Cloud Repository]

&#x20;       ↓ (fetch)

\[Local Repo (.git)]

&#x20;       ↓ (merge)

\[Working Directory]



**NOTE :**

1. working directory always communicates with local repo.

2\. local repo communicates  with cloud repo.







**git fetch** -- when we click on git fetch , it will sync cloud repo and local repo. Means it will update the diff between local and cloud repo.

like any new branches created in cloud, any new code is added in cloud. It will fetch, this info.





git fetch gets the data into local repo, but we don't see it in WD.

Then where it will store?



it will create a remote tracking branch  and store in that.



git fetch communicates between cloud repo and local repo

cloud ---> local repo



**git merge** always communicates between local repo and Working Directory. It will merge the code from remote tracking branch (local repo) to current branch WD.

local ---> WD



for example:

in cloud we have staging branch

and in local we have staging branch.



when we do git fetch it will create a remote tracking branch with name origin/staging branch in local repo.

Means it will store in .git folder



Then, when we do git merge, first it will see in which branch we are there in WD. If we are staging branch then it will compare the code, 
If same → displays result as "Already up to date"

If different →  changes merged

If conflict →  manual resolution needed



EX 2:

Cloud --> staging, Jahnavi

local --> staging



when we do get fetch, it will create two remotes branches origin/staging, origin/jahnavi in local repo and store the data in those branches.

means it will store in .git folder 

but not in local repos present in WD.



when we do git merge,
git merge origin/staging,
 first it will see in which branch we are present in WD. If we are in staging branch then it will see the code between origin/staging branch in local repo and staging branch present in WD. 

it will see code between local repo --staging and remote repo --origin/staging.

if everything is same, it will say up to date. if not, it will merge the code.

when we want to merge jahnavi branch code

git merge origin/jahnavi , but we are in staging branch in WD.Then also it will see the differences, if there are any differences, it will merge  staging (local repo)  and origin/jahnavi.

But it will not create jahnavi branch.

but if we want the code from origin/jahnavi to new branch jahnavi then,

we need to do the following:

git checkout -b jahnavi  ----creates a new branch jahnavi

git branch  
	staging
	jahnavi (current branch \*)
		

now git merge jahnavi/origin

it will see the code differences,as it is new one ,nothing is present in that. so it will merge the data.












**SOME IMPORTANT POINTS TO BE REMEMBERED:**

1. The code in Working Directory stores in a branch in a local physical memory.

2\. .git folder will create tracking between files and local git.

3\. It has the code that is commited, created branches and all history related to the file.

4\. if we remove .git folder, this tracking will be removed but files will be present in local memory.



5\. pull request -- one branch to one branch to sync the code, we raise PR request to destination branch owner from source branch.



local lo oka branch lo work cheyyali

cloud lo inko branch create

git loki pull chesaka, git lo create chesina branch ki pull request(PR) raise chesi merge  cheyyali ----daily task



6\. IF we commit anything, every commit consists of one commit id.

so, if we do any commit by mistake or want to go back to previous commit then with the commit ids we can go back to the desired commit.



Extension - git graph









