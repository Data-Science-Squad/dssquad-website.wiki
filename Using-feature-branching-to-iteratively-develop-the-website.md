The website is hosted on Netlify and deployed directly from the main branch of the the `dssquad-website` repository. The main branch is always deployable and should not be used during development. Website features (e.g. themes, pages, articles, etc.) should be developed in "feature branches" and merged into the main branch via pull requests.

An example workflow to :

```
git checkout -b home_page
git fetch origin
git merge origin/main
```
