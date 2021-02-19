The website is hosted on Netlify and deployed directly from the main branch of the the `dssquad-website` repository. The main branch is always deployable and should not be used during development. Website features (e.g. themes, pages, articles, etc.) should be developed in "feature branches" and merged into the main branch via pull requests.

An example workflow to :

```
git checkout main
git pull origin main
git checkout -b home-page
```

Once you've developed the feature, push the new feature branch using the following:

```
git add --all
git commit -m "created the home page"
git push origin home-page
```

To merge the feature into the main branch, sign in to GitHub and open a Pull Request.
