1) `git init`

2) `git add .`

3) `git commit -m "Add all my files"`

4) `git remote add origin https://github.com/yourusername/your-repo-name.git`

    [Upload of project from scratch require `git pull origin master . `  ] - ???

5) `git pull origin master`
    [If you get error `fatal: refusing to merge unrelated histories` you should type `git pull origin master --allow-unrelated-histories`]

6) `git push origin master `

## Push for main branch

1. Create your project in github.com
2. Create folder for your project
3. cd your project-folder
4. `git init`
5. `git checkout -b main`
> If your git version is 2.28 or upper, you can type:
`git init -b main`
6. `git remote add origin https://github.com/user_name/project_name.git`
7. `git add .`
8. `git commit -m "commit info"`
9. `git push origin main`
> If you have error like this:
`error: failed to push some refs to 'https://github.mydomain.info/Product/product.git'
hint: Updates were rejected because the tip of your current branch is behind its remote counterpart. Integrate the remote changes (e.g. hint: 'git pull ...') before pushing again.
See the 'Note about fast-forwards' in 'git push --help' for details.`
![](https://raw.githubusercontent.com/azamathasan/github-notes/main/rejected_error_main_branch.png)
> you can type:
`git push -f origin main`