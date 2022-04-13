Welcome to the cognixia wiki!

1. create a github issue

To create a github issue you must navigate to the issues tab of your repository.  
When in that tab, select new.
Give the issue a title, and a comment describing what the issue is.
Then select submit new issue.

2. Create a private repo and establish connection

First, on github you want to create a repository and make it private.
Next you'll want to open git bash and run the command ssh-keygen -t rsa
Follow the prompted steps, and input a passphrase
Then input cat (insert key file location here) to get the public key
copy that key and navigate to the settings section of github
from there, select ssh and gpg keys
Then select new SSH key, give the key a name you can understand and paste the full text of your public key in the lower text box, then click add new SSH key
After that, on the gitbash terminal you want to run ssh -T git@github.com
Follow the prompts and say yes, if done correctly, you should see a message with your user id
Next, you want to input git clone (The link to your SSH private repo)
This will clone your private repo

3. Fork a repository/Pull request

You will want to make your way to a public github repository you want to work on
on the right side of the screen, there will be a button to fork the repository, select that
Then create the fork
From there, edit one of the files and commit the changes
then go to the tab labeled "Pull Requests" and select new
from there, give a description as to why, and then create the pull request
from there, the original designer can decide if they want to merge or not

4. git pull and git fetch

git pull is used to update your local repository with the latest files from the remote repository
The command to use git pull is git pull origin (insert branch name)

git fetch is used to see if there have been any changes made to the remote repository that differ from your local repository
the command to use git fetch is git fetch origin (insert branch name)

5. Upstream branches
When you upstream a local branch, you are saving the remote branch push location to your local branch, so that they match.  This will allow you to not have to specify which remote branch you are pushing to everytime you push from your local repository.
The command to use, after you are connected to the remote repo is
git push -u origin (insert branch name)

Jenkins Topics:

Installing Jenkins
Creating a job
configuring jobs in jenkins
building jobs in jenkins
Jenkins build successes and failures
Github integration with jenkins
Webhook triggers to build in jenkins
Adding plugins to jenkins, and where to find them
Linking builds together
Adding new users
Setting permissions for users
Security
Role Based Security
Pipeline

