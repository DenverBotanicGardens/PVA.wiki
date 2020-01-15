Hello! This repository will primarily hold R code but Rick, you could create another repository for PHP code to interact with the MySQL database. You could even add Zeth (with pull+push but not admin rights) so he could help review your code and answer questions. For that you would initialize a repository using git init and git add    

I've been using Rstudio. It's nice. <https://www.rstudio.com/>     

I use GitBash <https://msysgit.github.io/> as the command line version (but you could download the GUI if that is easier).   

In the Git BASH command line I first clone the repository to a local location on my machine. I've used the P drive. Since this is all held on GitHub it probably shouldn't be on a shared drive since you want to pull and push changes from your personal copy.   

To update R:    
       
    # installing/loading the package:    
    if(!require(installr)) {     
    install.packages("installr"); require(installr)} #load / install+load installr    
     
    # using the package:
    updateR()       
    # this will start the updating process of your R installation.  It will check for newer versions, and if one is available, will guide you through the decisions you'd need to make.          
     

 
    
###Microsoft word is a little different    
###### Using Microsoft Word with git    
Version control in git is not set up to actually handle word documents so well (google docs has a version control) but there is a solution to use git for word docs...    

Use Pandoc to convert Word documents into markdown so you can review revisions by word (instead of by line).    
Download Pandoc     

       # .gitattributes file in root folder of your git project
       *.docx diff=pandoc
      
       # .gitconfig file in your home folder
       [diff "pandoc"]
         textconv=pandoc --to=markdown
         prompt = false
       [alias]
         wdiff = diff --word-diff=color --unified=1
    



##Clone, Pull, and Push!!   


###### Clone using GitBash   
To print working directory, where you are pointed on your computer    

     pwd     

Point to the folder you created for the repository in your P drive   

     cd /p/FolderForRepository 
     git clone https://github.com/DenverBotanicGardens/PVA.git    

If you'd like to clone the repository and name the folder where you'd like all the files, you may do so after the url   

     git clone https://github.com/DenverBotanicGardens/PVA.git PVAforAsMi
      

Now that you've cloned the 

###### Too far into your folders? 
You can back out of folders using    

     cd ..       


####### Starting your own repository
You'll make a folder on your computer, point to it (cd /p/foldername/foldername) and initialize the repository

     git init   

Add a remote alias to use instead of the URL type git remote add, the name you pick, and then the URL.

    git remote add AliasName https://github.com/....

Check remote name

     git remote


Check remote URL     

     git remote -v     

Add files you've created/added to your folder on your computer

     git add . 
     git status    
     git commit -m "message about this commit"
     git push AliasName master    

Make a readme file to explain the purpose of the repository. You'll have to edit this file in a text editor, save and push to your repository       

     touch README.md      
      
You'll then need to type in your GitHub username and password to push to the repository

I have accidentally tried to push files that are too big on an initial commit. When this happens, you'll need to undo the last commit and remove the large files. rm --cached and the file name will stage the giant file for removal but leave it on disk. Then need to commit the change with --amend to remove the file from the unpushed history.   

     git update--ref -d HEAD     
     git rm --cached -r    
     git rm --cached "giant_filename"
     git commit --amend -CHEAD      
     git push     
   
If you get a warning, "fatal: The current branch master has no upstream branch." then just commit and set the push to the current branch and remote as upstream:   

     git push --set-upstream origin master     

  
###### Push and Pull for existing repository
Once you've cloned the repository and made edits to any of the files you'll want to use the magic of version control to push your changes to the repository. However, someone else might have also made changes and you want to make sure they all match up!     

We want to know that it was you who pushed to a repository so set your name in GitBash by putting your name in place of the carrots

     git config --global user.name <name>

First you will want to see what all you've changed by asking for git status     

      git status    


If you haven't made any changes it will say something about nothing to commit, dir clean. If you've made changes, it will list those files. If you've made changes or add a whole new file, you'll want to stage these for a push. 

     git add .     


The period will add everything that's new. It should all list. You could also type out a specific file to add instead of the period. This stages the files to push to the repository. You still need to commit and push. In these steps it will check for any conflict and will show you where in the file more than one person made a change. You'll have a chance to pick which change stays and which goes before you push. First you commit with a message "-m". Then you'll push. To see which repository you are dealing with, check the URL with:     

           
     git remote -v
     git commit -m "The stage-based function was updated"
     git push



When there are spaces in the directory on your computer you will need to put a backslash (\) before each space. 

       cd /q/Research/All_Projects_by_Species/Corispermum_navicula/R\ code\ CoNa/Corispermum


If you have initialized a repository on your local machine before making a repository on GitHub you must go to your project

       cd /q/Research/All_Projects_by_Species/Corispermum_navicula/R\ code\ CoNa/Corispermum

Then you initialise the repository if you did not already do so when creating a new project in RStudio

       git init

You'll need a repository in GitHub to hold all the great code and results. In the upper right of the main Denver Botanic Gardens page click the green + New repository button. This will give you the URL for your new repository.

         git remote add origin <url>
         git push -u origin master


Then you add ., commit -m, and push....





