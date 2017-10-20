## Publishing via GitHub Pages
The template repository contains a script (`publish_gitbook.sh`) that automates building of the book, rebasing the local `gh-pages` branch on the remote `gh-pages` branch and then pushing to the origin.

Before we can run this script, we must establish the remote `gh-pages` branch on the GitHub repository. Note: you only have to do this the very first time.
```
git checkout —orphan gh-pages
    
# IMPORTANT Make sure you are in the right directory before executing the following 
# command because it will delete every in the cwd e.g. please do a ls -la
git rm -rf .
touch index.html
git add index.html
git commit -m 'Create publishing branch'
git push origin gh-pages.
```

Once we've added some content to the book and are ready to publish our first version, we can run the `publish_gitbook.sh` script. Make sure that any unstaged or uncommitted files are stashed or committed before you run the script, otherwise the script my fail or abort.
```
sh ./publish_gitbook.sh
```