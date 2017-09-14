Once per month, specs from all sources are merged together in this repo.

The procedure is the following.
Specs from Opal are directly merged in this repo, so there is nothing special to do.

# 1. Merging new specs from JRuby or TruffleRuby

Create a clone of jruby/jruby just for this purpose:
```bash
git clone https://github.com/jruby/jruby.git jruby-rubyspec 
cd jruby-rubyspec 
```

Extract the commits and push them on a branch of the local rubyspec repo:
```bash
git checkout master
git pull

SPECS_BRANCH=specs-`date +%F`
git checkout -b $SPECS_BRANCH

git filter-branch -f --subdirectory-filter spec/ruby f10ab6988d...

# Assuming the rubyspec repo is in the parent dir
git push -f ../rubyspec ${SPECS_BRANCH}:jruby
```

Integrate the new specs on top of master:
```bash
cd ../rubyspec
git checkout master
git pull

git branch -D jruby-rebased
git checkout -b jruby-rebased jruby

# LAST_MERGE is the parent of the first new spec commit
LAST_MERGE=`git log --grep='Merge.*commit' -n 1 --format=%H`
echo $LAST_MERGE

git rebase --onto master $LAST_MERGE

# Clean up the commit messages, in one terminal use:
git log -p master...
# and in the other
git rebase -i master
# You can check the diff of the commit you are rewording with
git diff HEAD^
```

Test if all specs pass on MRI latest release and 2.1:
```bash
chruby 2.4.0
../mspec/bin/mspec .

chruby 2.1.9
../mspec/bin/mspec .

# If you get failures, commit fixes on top until everything passes.
```

Merge to master and push:
```bash
git checkout master
git merge --ff-only jruby-rebased

git push
```

Wait for [Travis-CI](https://travis-ci.org/ruby/spec/builds) and [AppVeyor](https://ci.appveyor.com/project/eregon/spec-x948i/history), and fix if there is any error or failure.


# 2. Merging new specs from Rubinius

Look if there are new specs at https://github.com/rubinius/rubinius/commits/master/spec/ruby

Create a clone of rubinius/rubinius just for this purpose:
```bash
git clone https://github.com/rubinius/rubinius.git rubinius-rubyspec
cd rubinius-rubyspec
```

Extract the commits and push them on a branch of the local rubyspec repo:
```bash
git checkout master
git pull

SPECS_BRANCH=specs-`date +%F`
git checkout -b $SPECS_BRANCH

# This takes a while, be patient
git filter-branch -f --subdirectory-filter spec/ruby

# Assuming the rubyspec repo is in the parent dir
git push -f ../rubyspec ${SPECS_BRANCH}:rbx
```

Integrate the new specs on top of master:
```bash
cd ../rubyspec
git checkout master
git pull

git branch -D rbx-rebased
git checkout -b rbx-rebased rbx

# We need to find the last commit that was merged in ruby/spec
# For that,
cd ../rubinius-rubyspec
git log --oneline --decorate
# Copy the commit message corresponding to the last specs branch
cd ../rubyspec
LAST_MERGE=`git log --grep='<PASTED MESSAGE>' -n 1 --format=%H`
echo $LAST_MERGE

git rebase --onto master $LAST_MERGE

# Clean up the commit messages, in one terminal use:
git log -p master...
# and in the other
git rebase -i master
# You can check the diff of the commit you are rewording with
git diff HEAD^
```

Test if all specs pass on MRI latest release and 2.1:
```bash
chruby 2.3.0
../mspec/bin/mspec .

chruby 2.1.7
../mspec/bin/mspec .

# If you get failures, commit fixes on top until everything passes.
```

Create a Pull Request and when the CI passes, push directly to master (to avoid the Merge commit):
```bash
git checkout master
git merge --ff-only rbx-rebased

git push
```

Wait for [Travis-CI](https://travis-ci.org/ruby/spec/builds) and [AppVeyor](https://ci.appveyor.com/project/eregon/spec-x948i/history), and fix if there is any error or failure.


# 3. Merging back to JRuby

First update MSpec
```bash
cd ../jruby
git checkout master
git pull

# BUILD the project
./mvnw

git subtree pull -P spec/mspec --squash https://github.com/ruby/mspec.git master
# Add "ruby/mspec" between "Merge" and "commit", so that it looks like:
# Merge ruby/mspec commit 'sha...'
```

Then merge ruby/spec
```bash
git subtree pull -P spec/ruby --squash https://github.com/ruby/spec.git master

# If there are conflicts, you might use
git checkout --theirs FILE
git add FILE

# Add "ruby/spec" between "Merge" and "commit", so that it looks like:
# Merge ruby/spec commit 'sha...'
git push
```

Make sure they are fully synchronized:
```bash
diff -r spec/ruby ../rubyspec

# If not:
rm -rf spec/ruby
git clone https://github.com/ruby/spec.git spec/ruby
rm -rf spec/ruby/.git
git commit -am "Fully synchronize with ruby/spec"
```
Add tags for new failing specs
```bash
# JRuby
bin/jruby spec/mspec/bin/mspec run -Gfails -Gcritical -Gslow :language
bin/jruby spec/mspec/bin/mspec tag -Gfails -Gcritical -Gslow --add fails spec/ruby/SOME/SPEC_spec.rb

# TruffleRuby
tool/jt.rb test fast
tool/jt.rb tag spec/ruby/SOME/SPEC_spec.rb
```

# 4. Update in MRI:

```bash
rm -rf spec/rubyspec spec/mspec
git clone --depth 1 https://github.com/ruby/spec.git spec/rubyspec
git clone --depth 1 https://github.com/ruby/mspec.git spec/mspec   
rm -rf spec/rubyspec/.git spec/mspec/.git
```