Welcome to the EMC_post_refactor wiki!

# Update branch develop with your changes  
  Please refer to [the procedure of contributing changes in branch develop at UPP main repository](https://github.com/NOAA-EMC/EMC_post/wiki/UPP-Code-Development#contribute-changes-in-upp-main-development-branch-develop)

# Sync branch develop with the latest changes from UPP main repository(NOAA-EMC/EMC_post)
 ```  
  >git clone git@github.com:NOAA-EMC/EMC_post_refactor.git
  >cd EMC_post_refactor
  >git remote add upstream git@github.com:NOAA-EMC/EMC_post.git
  >git remote -v
  >git fetch upstream
  >git merge upstream/develop
  ** If there are any conflicts, solve and commit. 
  >git push origin
 ```
