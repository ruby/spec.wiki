Once per month, specs from all sources are merged together in this repo.
The procedure is the following.

# 1. Merging new specs from JRuby

Create a clone of jruby/jruby just for this purpose.
```bash
git clone https://github.com/jruby/jruby.git jruby-spec
cd jruby-spec
```

Let's extract the commit and push them on a branch of the rubyspec repo.
```bash
git checkout master
git pull

LAST_MERGE=`git log --grep='Merge.*commit' -n 1 --format=%H origin/master -- spec/ruby`
echo $LAST_MERGE

BRANCH=specs-`date +%F`
git checkout -b $BRANCH

git filter-branch -f --subdirectory-filter spec/ruby $LAST_MERGE..HEAD

# Assuming the rubyspec repo is in the parent dir
git push -f ../rubyspec $BRANCH:jruby
```