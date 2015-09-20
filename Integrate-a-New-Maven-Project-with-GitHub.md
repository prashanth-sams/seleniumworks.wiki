1| Create a new repository on GitHub   
   
2| Create a new Maven project inside local workspace   
   
3|  Open Terminal or Command prompt   

4| Move to the recently created project directory (using Terminal)   

5| Initialize the local directory as a Git repository   
`$ git init`    

6| Add the files in your new local repository. This stages them for the first commit.   
`$ git add .`   

7| Commit the files that you've staged in your local repository   
`$ git commit -m 'First commit'`   

8| Now go to the remote GitHub repository and copy the remote repository URL
![](https://help.github.com/assets/images/help/repository/copy-remote-repository-url-quick-setup.png)

9| In the Command prompt, add the URL for the remote repository where your local repository will be pushed.

	$ git remote add origin remote repository URL   
	# Sets the new remote    
	$ git remote -v    
	# Verifies the new remote URL   

10| Push the changes in your local repository to GitHub.

	$ git push origin master
	# Pushes the changes in your local repository up to the remote repository you specified as the origin

   

[Click Here](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/) for more info.