The website is hosted on Netlify and deployed directly from the `main` branch (production website) and the `develop` branch (development website). These branches should always be deployable and new website features are not pushed to these branches directly. New features (e.g. themes, pages, articles, etc.) should be developed in "feature branches" and merged (upon review) first into the develop branch for testing and then the main branch for production. Merging is done via Pull Requests.

An example feature branching workflow:

### Pull the current state of the remote develop branch

```
cd dssquad-website
git checkout develop
git pull origin develop
```

### Checkout a feature branch

```
git checkout -b new-hugo-theme
```

### Commit files and push the feature branch

```
git add --all
git commit -m "selected a new hugo theme that works with blogdown"
git push origin new-hugo-theme
```

### Submit Pull Request to merge feature branch into develop branch

https://github.com/Data-Science-Squad/dssquad-website/wiki/Creating-a-Pull-Request

To merge the feature into the `develop` branch, sign in to GitHub and open a Pull Request.
