Welcome to the EMC_post_refactor wiki!

# Code managers  
 *  Bo Cui(Bo.Cui@noaa.gov)
 *  Jesse Meng(Jesse.Meng@noaa.gov)  
 * Wen Meng(Wen.Meng@noaa.gov) 
 * Hui-ya Chuang(Hui-ya.Chuang@noaa.gov) 

# Branch develop Updates  
  The branch develop is the main develop branch for UPP re-engineering. There are two categories of commits in branch develop:  
* Syncing the changes from the UPP main repository (NOAA-EMC/EMC_post) (See [here](https://github.com/NOAA-EMC/EMC_post_refactor/wiki#sync-branch-develop-with-the-latest-changes-from-upp-main-repositorynoaa-emcemc_post) for procedure).
* Integrating the changes of UPP refactoring.  

# Integrate your changes in branch develop 
  Please refer to [the procedure of contributing changes in branch develop at UPP main repository](https://github.com/NOAA-EMC/EMC_post/wiki/UPP-Code-Development#contribute-changes-in-upp-main-development-branch-develop)  
  ** Any one from the list of code managers has authority merging the pull request and notify the rest of code manager for the new commit.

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
