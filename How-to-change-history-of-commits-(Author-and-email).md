1. Install git-filter-repo  
sudo apt install git-filter-repo

2. Clone target project  
git clone YOUR_REPOSITORY_ADDRESS

3. Check the history of commits  
cd YOUR_CLONED_PROJECT_FROM_REPOSITORY  
git log

4. Make a mailmap file to replace the history   
echo "new_author <new_email@example.com> old_author <old_email@example.com>"  >>  mailmap

5. Change the history of commits  
cd YOUR_CLONED_PROJECT_FROM_REPOSITORY  
git filter-repo --mailmap ../mailmap

6. Add address of the remote  
git remote add origin ADDRESS-OF-THE-REMOTE

7. Force push  
git push -f
or
git push --set-upstream origin BRANCH_NAME

8. Check the changed history of commits  
cd YOUR_CLONED_PROJECT_FROM_REPOSITORY  
git log

also you need to see the listed below.  
https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address