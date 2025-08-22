# Auto_Commit_and-Sync
This repo contains steps for auto commit and sync your project (VS Code) with your repo on git.

To do this follow the below steps.

  1. Make a empty project repo on github

  2. Open your VS Code terminal inside your project folder:
     ```
     git init
     git remote add origin https://github.com/username/repo_name.git
     git branch -M main
     ```
  3. First Push
     ```
     git add .
     git commit -m "Initial commit"
     git push -u origin main
     ```
  4. ### Make a file auto-sync.sh inside your project:
     ```
      while true
      do
        git add .
        git commit -m "Auto-commit at $(date)"
        git push origin main
        sleep 60   
      done
     ```

5.  Open GIT BASH
   Run these commands manually once
```
git pull --rebase origin main
git push origin main

```

6. Run your script in GIT BASH again
  ```
   ./auto-sync.sh
  ```

Using this steps you can auto commit and sync your VS code project with GITHUB Repo 

but, GIT BASH should not be closed


- By Jainam  Bheda
