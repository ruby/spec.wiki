Once per month, specs from all sources are merged together in this repo.

# New

Synchronising specs between the ruby/spec repository and Ruby/JRuby/TruffleRuby should be performed in the following order:
- pushing changes made in Ruby implementations to `ruby/spec` (upstreaming)
- pulling ruby/spec changes back from `ruby/spec` to Ruby implementations (downstreaming)

Most of the work is already automated by the [sync-rubyspec.rb](https://github.com/ruby/mspec/blob/master/tool/sync/sync-rubyspec.rb) script.


## Prerequisites


### Install `chruby`

To check locally that new specs pass on all supported Ruby versions specs will be run on the lowest and the highest supported Ruby versions. To switch between Ruby versions a `chruby` command is used. Use https://github.com/postmodern/chruby to install it.

If ZSH is used locally then `chruby` should be installed not only in `~/.zshrc` but also in `~/.zshenv` to be available in non-interactive sessions (when the script runs the `chruby` command).


### Install Ruby versions to run specs

Get the lowest and the highest supported (by `ruby/spec`) Ruby versions from the [README.md](https://github.com/ruby/spec/blob/master/README.md) or [CI config](https://github.com/ruby/spec/blob/master/.github/workflows/ci.yml). Use `ruby-install` command to install them to the `~/.rubies` directory (https://github.com/postmodern/ruby-install). The specs also will be run on the current Ruby head.


### Layout

It's expected by the script that MSpec and `ruby/spec` working directories are siblings:

```
mspec
rubyspec
```

The Ruby, JRuby and TruffleRuby Git repositories will be cloned by the script into the `mspec/tool/sync` directory.


## Upstream MSpec changes in MRI, JRuby and TruffleRuby

1. Check if there are any changes under `spec/mspec` in TruffleRuby, JRuby, Ruby (and `git checkout master && git pull` in each)
2. If so, `cd mspec/tool/sync`, `ruby sync-rubyspec.rb --mspec <name>`:
    - `ruby sync-rubyspec.rb --mspec mri`
    - `ruby sync-rubyspec.rb --mspec jruby`
    - `ruby sync-rubyspec.rb --mspec truffleruby`


## Upstream `ruby/spec` changes in MRI, JRuby and TruffleRuby

1. Build Ruby head
2. `cd mspec/tool/sync`, `ruby sync-rubyspec.rb mri` 
3. `cd mspec/tool/sync`, `ruby sync-rubyspec.rb jruby`
4. `cd mspec/tool/sync`, `ruby sync-rubyspec.rb truffleruby`
5. `cd rubyspec`, `git push`
6. [Check ruby/spec CI](https://github.com/ruby/spec/commits/master) and fix it until gets green

Use `TEST_MASTER=false ...` to skip testing against Ruby head.


### How to build Ruby head

The main instruction is located [here](https://docs.ruby-lang.org/en/master/contributing/building_ruby_md.html). But in short the following commands should be executed locally in the Ruby working directory after cloning Ruby Git repository:

```
$ ./autogen.sh
$ mkdir ~/.rubies
$ ./configure --prefix="${HOME}/.rubies/ruby-master" --disable-install-doc
$ make install
```

Ruby dev build will be available as `ruby-master` with `chruby` command.


## Downstream ruby/spec to MRI, JRuby and TruffleRuby

The Ruby, JRuby and TruffleRuby Git repositories should be cloned (or reuse ones in `mspec/tool/sync`)

On macOS `pbpaste` could be used instead of `xsel` command.


### Ruby

```
$ cd ruby
$ spec/mspec/tool/pull-latest-mspec-spec
$ make test-spec MSPECOPT="-j"
$ make test-bundled-gems-spec
```

### JRuby

1. Run the following commands:
```
$ cd jruby
$ git checkout -b update-specs
spec/mspec/tool/pull-latest-mspec-spec
```

2. Make a PR (Milestone: Non-Release)
3. Check CI, tag failed specs with `xsel -b | spec/mspec/tool/tag_from_output.rb`


### TruffleRuby

1. Run the commands:

```
cd truffleruby
git checkout -b bd/update-specs-YYYYMMDD
spec/mspec/tool/pull-latest-mspec-spec
jt --build test fast
```

2. Commit slow tags (message: `Add slow tags`)
3. Tag failed specs with `xsel -b | spec/mspec/tool/tag_from_output.rb` (message: `Add tags for new failing specs`)
4. Make a PR


# Old

The procedure is the following.
Specs from Opal are directly merged in this repo, so there is nothing special to do.

## 1. Merging new specs from JRuby, TruffleRuby and MRI

A tool is now available in MSpec that entirely automates this section:
https://github.com/ruby/mspec/blob/master/tool/sync/sync-rubyspec.rb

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


## 2. Merging new specs from Rubinius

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


## 3. Merging back to JRuby and TruffleRuby

First update MSpec
```bash
cd ../jruby
git checkout master
git pull

# BUILD the project
./mvnw

spec/mspec/tool/pull-latest-mspec-spec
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

## 4. Update in MRI:

```bash
spec/mspec/tool/pull-latest-mspec-spec
```