Welcome to the raukrBest wiki!

Here you will know how I develop this package.

#Create a new repository on GitHub. To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub.

#Open the terminal and go to the project directory of package.

```cd /Users/zhuliu/Desktop/R_and_Workshop/RaukR2021/raukrBest```

#Initialize the local directory as a Git repository.

```git init -b main```

#Add the files in your new local repository.

```git add .```

#Commit the files that you've staged in your local repository.

```git commit -m "First commit"```

#At the top of your GitHub repository's Quick Setup page, click  to copy the remote repository URL.

#In Terminal, add the URL for the remote repository where your local repository will be pushed.

```git remote add origin https://github.com/Zhuang-Bio/RaukRtestPackage.git```

```git remote -v```

#Push the changes in your local repository to GitHub.

```git push -u origin main```



This is my first R package.
Tue, 15 Jun, 2021, Uppsala, Sweden


If you want to play around with it, please go head.

```devtools::install_github("Zhuang-Bio/RaukRtestPackage")```
