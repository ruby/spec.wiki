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

LAST_MERGE=`git log --grep='Merge.*commit' -n 1 --format=%H master -- spec/ruby`
echo $LAST_MERGE

BRANCH=specs-`date +%F`
git checkout -b $BRANCH

git filter-branch -f --subdirectory-filter spec/ruby f10ab6988d360913abc24b019d83bf136ecc05c8...

# Assuming the rubyspec repo is in the parent dir
git push -f ../rubyspec $BRANCH:jruby
```

Let's integrate them in the specs
```bash
cd ../rubyspec
git checkout master
git pull

git checkout -b jruby-rebased jruby
LAST_MERGE=`git log --grep='Merge.*commit' -n 1 --format=%H`       
echo $LAST_MERGE

git rebase --onto master $LAST_MERGE

# Clean up the commit messages, in one terminal use:
git log -p master...
# and in the other
git rebase -i master
```