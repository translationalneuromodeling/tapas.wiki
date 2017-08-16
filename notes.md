# Upload process:

* change the tapas folder with the new files
* change the readme.txt with new version and other notes
* commit to git repository at tnurepository.ethz.ch
* create zip with name tapas.zip
* go to : http://www.translationalneuromodeling.org/downloads/admin.php
* create new version. (new version: x.x.x.x)
* inform everyone from forum, TNU

# Including toolboxes/wikis as subtree to tapas

This follows the [git-scm subtree-merging description](https://git-scm.com/book/en/v1/Git-Tools-Subtree-Merging)

## Initialization

```
  git clone git@tnurepository.ethz.ch:TNU/tapas.wiki.git tapas-wiki
  cd tapas-wiki/
  git remote add physio-wiki-remote git@tnurepository.ethz.ch:physio/physio-public.wiki.git
  git fetch physio-wiki-remote
  git checkout -b physio-wiki-branch physio-wiki-remote/master
  git checkout master
  git read-tree --prefix=PhysIO/ -u physio-wiki-branch
  git commit -m 'Added PhysIO Wiki via subtree merge'
  git push
```

## Updating later changes from toolbox into TAPAS

```
git checkout physio-wiki-branch
git pull
git checkout master
git merge --squash -s subtree --no-commit physio-wiki-branch # suppresses all commit messages from other repo, i.e., "squashes"
git commit
git push
```
