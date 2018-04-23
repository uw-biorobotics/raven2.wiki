#  Development workflow

## Introduction

In [raven-II](https://github.com/uw-biorobotics/raven2) we encourage collaborative work.

Everyone is welcome to join and to implement a  new feature, fix  bugs, give
general advice, etc. Also, we try to discuss everything and to review each
other's work so that many eyes can see more thus raising the quality.

As some of you already know, software development is not just coding. Many
software engineering tasks have to be done in order to produce *good* code. For
example: setting up infrastructure, designing, testing, documenting,
assisting new developers (we are doing it here), and of course programming.

But even programming is not all about writing the code, it is about writing the
code *and* preparing it so that the code can be understood and maintained by 
others and included in the project.

Both producing the code and bringing it to the project are important parts of
the game -- without the code there is nothing to bring in, and having the code
outside is a no-win for anyone.

As already said above, we review changes. This idea was borrowed from
successful projects like Linux, Python, SAGE and many more. In short, each
change is first reviewed by other developers and only when it is approved
is the code pushed in.

Just it takes effort to write good and clear code, reviewing other's work needs
effort too. There are best practices we try to follow  so that reviewing is fun and effective
for both the author and the reviewer. 


A developer makes a "pull request"  when they have completed and initially tested a modification to 
a branch of the code (a pull request could also be made from a forked version of the project).  
The request goes to project maintainers who then review the changes and can make comments in return, 
and when satisfied can merge the changes into a main or pre-release branch. 

Raven-II pull requests are managed by [Applied Dexterity](http://applieddexterity.com) or the [BioRobotics Lab](http://brl.ee.washington.edu)

# How to contribute to the code base

## License

By submitting your change (e.g. patch or pull request), you agree to let your work be licensed the.
 GNU LESSER GENERAL PUBLIC LICENSE v3.0 (see the LICENSE file for details) covers all files in the Raven-II repository unless stated otherwise.
 
Then send a GitHub pull request against the repository. We'll review it and push it in. 

The basic work-flow  is a follows:

1. Create your git environment, if it was not created earlier.
2. Pick an issue to fix or a feature to add.
3. Create a new branch from the branch which your change is targeting.
4. Modify code and/or create tests of it.
5. Be sure that all tests of Raven-II pass. (Testing document in the works)
6. Only then commit the changes.
7. Create a  pull request on GitHub.

After you've submitted your pull request, it will be reviewed by reviewers.
They may request you to make changes, in which case you may need to:

* Update your pull request
* Synchronize with master uw-biorobotics/raven2

All those are described in Workflow process, but before
you read that, it would be useful to acquaint yourself with Coding
conventions in Raven-II.


# Raven Coding Style

Much of the Raven code was developed before determining a style guide and therefore many older files are not congruent with the guidlines specified in this repository. Updating the old files may be the subject of future work, but for now we advise all new files follow the conventions detailed here.

Two files in this repo exist for ensuring code compliance with common Raven style conventions: 

* .clang_format -- configuration file used by [Clang](http://clang.llvm.org/docs/ClangFormat.html) to clean up whitespace errors

* cpplint_raven.py -- python script to detect code style errors 

When naming objects, names should identify what a function, class, or variable does in as simple a way as possible. Only abbreviate words in cases where it is very obvious (e.x. amp for Ampere). 
Other naming conventions:

* functions should be named using lowerCamelCase ( e.x. void someFunctionForFun (void) )

* file names should be lower case without spaces (use  _ for separating words (e.x. grav_comp.cpp))

* variables currently don't have a standard naming convention.


### Clang Setup (linux)

Install **clang_format**:

    $ sudo apt-get install -y clang-format-3.6

Then symlink or copy in the root of your project directory the file ``.clang_format``, located in this repo. For example, place it on your computer here:

    /opt/raven_2/raven_ros/raven_2/.clang_format

Now any file inside your project directory will be formatted with the Raven whitespace conventions.

> **Note: clang makes changes to your files and while it is highly unlikely these changes will affect code execution behavior, this cannot be guaranteed**

### Clang Usage

Open your preferred terminal.

Format single file:

    clang-format-3.6 -i -style=file file.cpp
    
or to output changed file and compare with a diff tool:

    clang-format-3.6 -style=file file.cpp > file_clanged.cpp

Format entire directory recursively including subfolders:

    find . -name '*.h' -or -name '*.hpp' -or -name '*.cpp' | xargs clang-format-3.6 -i -style=file $1
    
For more information on Clang, please refer to the [Clang documentation](https://clang.llvm.org/docs/ClangFormatStyleOptions.html).


### Cpplint Setup

Copy  the file ``cpplint_raven.py``, located in this repo to the root of your project directory. For example, place it on your computer here:

    /opt/raven_2/raven_ros/raven_2/cpplint_raven.py

### Cpplint Usage

Open your preferred terminal.

Run on a single file:

    python cpplint_raven.py file.cpp 2> file_linted.txt
    
Run on entire directory recursively including subfolders:

    python cpplint_raven.py $( find . -name \*.h -or -name \*.cpp | grep -vE "^\.\/build\/" ) 2> cpplint_results.txt

Output a error categorical summary of a project:

    python cpplint_raven.py --counting=detailed $( find . -name \*.h -or -name \*.cpp | grep -vE "^\.\/build\/" ) 2>&1 | grep -e "Category" -e "Total error"
    
The style guide and cpplint_raven.py are based on those developed by Google. For more information on the lint tool, see message below.

This is automated checker to make sure a C++ file follows Google's C++ style
guide (https://google.github.io/styleguide/cppguide.html). As it
heavily relies on regular expressions, cpplint.py won't catch all violations of
the style guide and will very occasionally report a false positive. There is a
list of things we currently don't handle very well at the top of cpplint.py,
and we welcome patches to improve it.

The linting tool takes a list of files as input. For full usage instructions,
please see the output of:

    ./cpplint_raven.py --help


##  Comments

###  File header blocks

All files should have two block comments at the top.

The first should define the copyright, license and warranty rules that apply to all files.  Copy this from existing up-to-date .cpp files.

The second should define the file. It should include sections in the comment which contain the following tags:
* `\file` - file name
* `\brief` - a one line description of the file
* `\desc` - a longer description of the file and potentially any algorithms that were used
* `\fn` - list of functions and where they are referenced in the file
* `\log` - a log of when changes were made and by whom
* `\author` - a list of people who have edited the file, sorted by date of persons first change
* `\data` - date the file was created
* `\ingroup` - what group is this file a part of (should generally be part of control in master)

These tags are used by Doxygen for automatic generation of documentation.

**Example**

``` C
/** \file  grav_comp.cpp
 *
 *  \brief Functions for calculating gravity torques
 *
 *  \desc  These functions will calculate gravity loads on each of the first 3 DOFs with predefined mass properties.
 *         However, arbitrary gravity vectors can be specified in the currParams data structure, which are then
 *         used in these calculations.
 *
 *  \fn    These are the 3 functions in grav_comp.cpp file. 
 *         Functions marked with "*" are called explicitly from other files.
 *             (1) getCurrentG
 *        *(2) getGravityTorque         :uses (1)(3)
 *             (3) getMotorTorqueFromJointTorque
 * 
 *  \log   Re-written March 2013 by Andy Lewis and Hawkeye King
 *         Equations re-derived for UW Kinematics formulations for Raven II
 *         See Andy's MS thesis or ICRA '14 paper for technical details.
 * 
 *  \author Hawkeye King
 *          Andrew Lewis
 *
 *  \date February 2013
 *
 *  \ingroup control
 */
 ```


### Functions
Doxygen tags are also needed in an initial multi-line comment inside each function:

* The first line should define the function name
* `\brief` - defines what the function does
* `\param` - one line for each parameter and what the value means in english
* `\return` - one line for each parameter returned and what the value means in english (should include values returned from a return statement or a change to a variable passed by reference)

**Example**

``` C
/**
* getCurrentG()
* \brief Return the current gravity vector from whatever power knows it
*
* \param device   the robot device that needs gravity compensation
* \param m        the current mechanism (arm) being compensated
*
* \return gravity vector in m/s^2
*/
```

# Getting Started: Create your environment

The first step to contributing to the code base is creating your development environment.
This is done only once.   

## Set up git

### Install git

**Linux-like systems**:

Install git via your native package management system:

    $ yum install git

or

    $ sudo apt-get install git

**Windows and Mac OS X**:

The easiest way to get `git` is to download GitHub's software, 
which will install git, and also provide a nice GUI (this tutorial will be based on the command line interface). 
Note, you may need to go into the GitHub preferences and choose the "Install Command Line Tools" option to
get git installed into the terminal.

If you do decide to use the GitHub GUI, you should make sure that any "sync
does rebase" option is disabled in the settings.

### Configure git settings

Git tracks who makes each commit by checking the user’s name and email.
In addition, we use this info to associate your commits with your GitHub account.

To set these, enter the code below, replacing the name and email with your own (`--global` is optional).

    $ git config --global user.name "Firstname Lastname"
    $ git config --global user.email "your_email@youremail.com"

The name should be your actual name, not your GitHub username (and keep the quotation marks!).

Sometimes git will open an editor for you to input or modify information.  To set your editor preference:

   $ git config --global core.editor "XXXX"

where XXXX is your favorite text editor. 

These global options (i.e. applying to all repositories) are placed in `~/.gitconfig`. To edit the file from command line: 

    $ git config --global --edit

You can edit this file to add setup colors and some handy shortcuts: 

    [user]
        name = Firstname Lastname
        email = your_email@youremail.com

    [color]
        diff  = auto
        status= auto
        branch= auto
        interactive = true

    [alias]
        ci = commit
        di = diff --color-words
        st = status
        co = checkout
        log1 = log --pretty=oneline --abbrev-commit
        logs = log --stat

### Mergetools

Git is setup to use a merge tool. I recommend you setup a diff and merge tool such as kdiff3 or diffmerge. On a mac a config for kdiff3 looks like: 

    [difftool "kdiff3"]
        path = /Applications/kdiff3.app/Contents/MacOS/kdiff3
        trustExitCode = false
    [difftool]
        prompt = false
    [diff]
        tool = kdiff3
    [mergetool "kdiff3"]
        path = /Applications/kdiff3.app/Contents/MacOS/kdiff3
        trustExitCode = false
    [mergetool]
        keepBackup = false
    [merge]
        tool = kdiff3

### Tune bash prompt

It can be convenient in future to tune the bash prompt to display the current git branch.

The easiest way to do it, is to add the snippet below to your .bashrc or .bash_profile:

    PS1="[\u@\h \W\$(git branch 2> /dev/null | grep -e '\* ' | sed 's/^..\(.*\)/{\1}/')]\$ "

But better is to use `git-completion` from the `git` source. This also has the advantage of adding tab completion to just about every git command. It also includes many other useful features, for example,
promptings. To use `git-completion`, first download the `git` source code (about 27 MiB), then copy
the file to your profile directory::

    $ git clone git://git.kernel.org/pub/scm/git/git.git
    $ cp git/contrib/completion/git-completion.bash ~/.git-completion.sh

Read instructions in `~/.git-completion.sh`

Note that if you install git from the package manager in many Linux distros, this file is already installed for you.  You can check if it is installed by seeing if tab completion works on git commands (try, e.g., `git commi<TAB>`, or `git log --st<TAB>`). You can also check if the PS1 commands work by doing something like::

    $ PS1='\W $(__git_ps1 "%s")\$ '

And your command prompt should change to something like::

    Raven-II master$

Note, it is important to define your PS1 using single quotes ('), not double quotes ("), or else bash will not update the branch name.

### Create GitHub account

As you are going to use [GitHub](github.com) you should have a GitHub account. If you have not one yet then sign up at: https://github.com/signup/free

### Set up SSH keys

To establish a secure connection between your computer and GitHub see detailed instructions at https://github.com/settings/keys.

### Fork Raven-II project

Create your own *fork* of the Raven-II project (if you have not yet). Go to the Raven-II GitHub repository: https://github.com/uw-biorobotics/raven2

and click the “Fork” button.

Now you have your own repository for the Raven-II project. If your username in GitHub is `mynick` then the address of the forked project will look something like: https://github.com/mynick/raven2

### Clone Raven-II

On your machine browse to where you would like to store Raven-II, and clone (download) the latest
code from Raven-II's original repository:

    $ git clone git://github.com/uw-biorobotics/raven2.git
    $ cd raven2

Then assign your read-and-write repo to a remote called "github":

    $ git remote add github git@github.com:mynick/raven2.git


For more information about GitHub forking and tuning see: [1](http://help.github.com/pull-requests/), [2](http://help.github.com/fork-a-repo/) or [3](http://help.github.com/linux-set-up-git/)

## Install other software

### ROS 
Currently using ROS kinetic, we recommend doing full install

**Linux-like systems**:

follow the instructions on the ROS wiki - http://wiki.ros.org/kinetic/Installation/Ubuntu

**Windows and Mac OS X**:

A docker container will be coming later this year to facilitate development in these environments. (You can look at the early container at abrahq/raven_dev)

# Workflow process

## Pick an issue to fix or develop a new feature

### Issues
There is a list of open issues in the [issues tab](https://github.com/uw-biorobotics/raven2/issues). If you find another issue, open a claim on the issue page before addressing it so that people can find it.

### Features
The Raven-II is a development platform so this is where we expect to see the most contributions. Features should be new, not block the control loop from running in real time, and help other users of the Raven-II platform.

## Create a new branch

Typically, you will create a new branch to begin work on a new issue. Also pull request related with them.
See the next section for naming branches.

To create and checkout (that is, make it the working branch) a new branch, say `issue/11`:

    $ git branch issue/11
    $ git checkout issue/11

or in one command using :1

    $ git checkout -b issue/11

To view all branches, with your current branch highlighted, type:

    $ git branch

And remember, **never type the following commands in master**: `git merge`, `git commit`, `git rebase`.

### Branch names

* Briefly describe the topic of the patch or pull request.
* Include the issue number if you know it. (e.x. `issue/11` if the branch fixes issue 11 or `feature/control_10kHz` might define a new control loop that runs at 10kHz instead of 1kHz.)

## Modify code

Do not forget that all new functionality should be tested, and all new methods, functions, and classes should have doctests showing how to use them.

Keep in mind, doctests are *not* tests. Think of them as examples that happen to be tested. Some key differences:

- write doctests to be informative; write regular tests to check for regressions and corner cases. 
- doctests can be changed at any time; regular tests should not be changed.

In particular, we should be able to change or delete any doctest at any time if it makes the docstring better to understand.


Be sure that all tests of [raven_2](https://github.com/uw-biorobotics/raven2) pass.
(A testing document is in the works)

Remember to use `clang-format` and `cpplint_raven.py` after making any changes.

## Commit the changes

You can check what files are changed:

    $ git status

Add new files to the index if necessary:

    $ git add new_file.py

Check total changes:

    $ git diff

You are ready to commit changes locally. A commit also contains a `commit
message` which describes it.  See the next section for guidelines on writing
good commit messages. Type:

    $ git commit

An editor window will appear automatically in this case. In Linux, this is vim by default. You
can change what editor pops up by changing the `$EDITOR` shell variable.

Also with the help of option `-a` you can tell the command `commit` to automatically stage files
that have been modified and deleted, but new files you have not told git about will not be
affected, e.x.,:

    $ git commit -a

If you want to stage only part of your changes, you can use the interactive commit feature.  Just type:

    $ git commit --interactive

and choose the changes you want in the resulting interface.

### Writing commit messages

The commit message has two parts: a title (first line) and the body. The two
are separated by a blank line.

**Title (summary)**

Commit message titles summarise what the commit does.
Tools like ``git shortlog`` or even GitHub only show the first line of the commit by
default, so it is important to convey the most important aspects of the commit in the first line.

* Keep to 71 characters or less.
    
    This allows the one-line form of the log to display the summary without wrapping.

* Do not end with a period (full stop).
* Provide context for the commit if possible, 

  e.g. ``integrals: Improved speed of heurisch()``
  instead of just ``Improved speed of heurisch()``
  
> A commit won't always be seen in the context of your branch, so it is often
> helpful to give each commit some context. This is not required, though, as
> it is not hard to look at the commit metadata to see what files were
> modified or at the commit history to see the nearby related commits.

Try to avoid short commit messages, like "Fix", and commit messages that give
no context, like "Found the bug".  When in doubt, a longer commit message is
probably better than a short one.

**Body**

Commit messages are intended for human readers, both for people who will be reviewing
your code right now, and for people who might come across your commit in the future
while researching some change in the code. Thus, include information that helps others 
understand your commit here, if necessary.

* **Make sure to leave a blank line after the summary**
* Keep all lines to 78 characters or less
  (so they can be easily be read in terminals which don't automatically wrap lines.)
* Give an overview of what the commit does if it is difficult to figure out just 
  from looking at the diff. 
* Include other relevant information, e.g.

  * Known issues
  * A concrete example (for commits that add new features/improve performance etc.)

* Use bullet lists when suitable
* Feel free to use Unicode characters, such as output from the Raven-II Unicode pretty printer.
* Use plain English

**Example of a good commit message**

Here is an example commit message (from the commit from the [sympy project](https://github.com/sympy/sympy)):

    integrals: Improved speed of heurisch() and revised tests

    Improved speed of anti-derivative candidate expansion and solution
    phases using explicit domains and solve_lin_sys(). The upside of
    this change is that large integrals (those that generate lots of
    monomials) are now computed *much* faster. The downside is that
    integrals involving Derivative() don't work anymore. I'm not sure
    if they really used to work properly or it was just a coincidence
    and/or bad implementation. This needs further investigation.

    Example:

    In [1]: from sympy.integrals.heurisch import heurisch

    In [2]: f = (1 + x + x*exp(x))*(x + log(x) + exp(x) - 1)/(x + log(x) + exp(x))**2/x

    In [3]: %time ratsimp(heurisch(f, x))
    CPU times: user 7.27 s, sys: 0.04 s, total: 7.31 s
    Wall time: 7.32 s
    Out[3]:
       ⎛ 2        x                 2⋅x      x             2   ⎞
    log⎝x  + 2⋅x⋅ℯ  + 2⋅x⋅log(x) + ℯ    + 2⋅ℯ ⋅log(x) + log (x)⎠          1
    ──────────────────────────────────────────────────────────── + ───────────────
                                 2                                      x
                                                                   x + ℯ  + log(x)

    Previously it took 450 seconds and 4 GB of RAM to compute.




## Create a patch file or pull request for GitHub

Be sure that you are in your own branch, and run::

    $ git push github issue/11

This will send your local changes to your fork of the Raven-II repository.
Then navigate to your repository with the changes you want someone else to pull:

    https://github.com/mynick/raven2

Select branch, and press the `Pull Request` button.
After pressing the `Pull Request` button, you are presented with a preview page containing
* a textbox for the **title**
* a textbox for the **description**, also referred to as the opening paragraph (OP)
* the commits that are included

The title and description may already have been pre-filled but they can be changed (see 
`Writing pull request title and description`_). 
Markdown is supported in the description, so you
can embed images or use preformatted text blocks.
You can double check that you are committing the right changes by
* switching to the `Commits` tab to see which commits are included (sometimes unintended commits can be caught this way)
* switching to the `Files Changed` tab to review the diff of all changes

When you are ready, press the `Send pull request` button. The pull request is sent immediately and 
you’re taken to the main pull request discussion and review page. Additionally, all repository collaborators and followers will see an event in their dashboard.

If there isn't an issue that the pull request addresses, one should be created so even if the 
pull request gets closed there is a redundant reference to it in the issues.

### Writing pull request title and description

You might feel that all your documentation work is done if you have made good commit messages.
But a good title and description will help in the review process.

The title should be brief but descriptive.

* Give your pull request a helpful title that summarises what your contribution does. In some cases `Fix <ISSUE TITLE>` is enough `Fix #<ISSUE NUMBER>` is not enough. Example, **don't** write "fixes #11" there; such references are more useful in the description section.

* **do** include the prefix "[WIP]" if you aren't ready to have the pull request merged and remove the prefix when you *are* ready

The description (also called the OP or Opening Paragraph) is a good place to:

* show what you have done, perhaps comparing output from master with the output after your changes
* refer to the issue that was addressed like "#11"; that format will automatically create a link to the corresponding issue or pull request, e.g. "This is similar to the problem in issue #11...". This format also works in the discussion section of the pull request.
* use phrases like "closes #11" or "fixed #11" (or similar that [follow the auto-close syntax] (https://help.github.com/articles/closing-issues-via-commit-messages) and are also [discussed here] (https://github.com/blog/1506-closing-issues-via-pull-requests)) then those other issues or pull requests will be closed when your pull request is merged. Note: this syntax does not work in the discussion of the pull request.

See also [github's own guidelines for pull requests](https://github.com/blog/1943-how-to-write-the-perfect-pull-request)

### Update your pull request

If you need to make changes to a pull request there is no need to close it.
The best way to make a change is to add a new commit in your local repository
and simply repeat push command:

    $ git commit
    $ git push github issue/11

Note that if you do any rebasing or in any way edit your commit history, you will have to add
the `-f` (force) option to the push command for it to work:

    $ git push -f github

You don't need to do this if you merge, which is the recommended way.

### Synchronize with master `uw-biorobotics/raven2`

Sometimes, you may need to merge your branch with the upstream master. Usually
you don't need to do this, but you may need to if

* Someone tells you that your branch needs to be merged because there are
  merge conflicts.

* Github/Travis tells you that your branch could not be merged.

* You need some change from master that was made after you started your branch.

Note, that after cloning a repository, it has a default remote called `origin`
that points to the `uw-biorobotics/raven2` repository.  And your fork remote named as
`github`. You can observe the remotes names with the help of this command::

    $ git remote -v
    github  git@github.com:mynick/raven2.git (fetch)
    github  git@github.com:mynick/raven2.git (push)
    origin  git://github.com/uw-biorobotics/raven2.git (fetch)
    origin  git://github.com/uw-biorobotics/raven2.git (push)


As an example, consider that we have these commits in the master branch of
local git repository::

    A---B---C        master

Then we have divergent branch `issue/11`::


    A---B---C           master
             \
              a---b     issue/11

In the meantime the remote `uw-biorobotics/raven2` master repository was updated too::

    A---B---C---D       origin/master
    A---B---C           master
             \
              a---b     issue/11

There are basically two ways to get up to date with a changed master: merging
and rebasing. **In general, rebasing should only be used before you make a pull
request to Raven-II. Once the pull request is made your code is considered public
and the history should not be changed through rebasing. See below for the
reasons for this.**

### Merging

Merging creates a special commit, called a "merge commit", that joins your
branch and master together:

    A---B---C------D       origin/master
             \      \
              \      M     merge
               \    /
                a--b       issue/11


Note that the commits ``A``, ``B``, ``C``, and ``D`` from master and the
commits ``a`` and ``b`` from ``issue/11`` remain unchanged. Only the new
commit, ``M``, is added to ``issue/11``, which merges in the new commit
branch from master.

### Rebasing

Rebasing essentially takes the commits from ``issue/11`` and reapplies
them on the latest master, so that it is as if you had made them from the
latest version of that branch instead. Since these commits have a different
history, they are different (they will have different SHA1 hashes, and will
often have different content):

    A---B---C---D---a'---b' origin/master

Rebasing is required if you want to edit your commit history (e.g., squash
commits, edit commit messages, remove unnecessary commits). **In general, if
you want to rebase you should only rebase before you submit a pull request.**

### How to merge

First merge your local repository with the remote:

    $ git checkout master
    $ git pull

This results in:

    A---B---C---D       master
             \
              a---b     issue/11

Then merge your `issue/11` branch from `issue/11`::

    $ git checkout issue/11
    $ git merge master

If the last command tells you that conflicts must be solved for a few indicated files.

If that's the case then the marks **>>>** and **<<<** will appear at those files. Fix the
code with **>>>** and **<<<** around it to what it should be.
You must manually remove useless pieces, and leave only new changes from your branch.

The best way to accomplish this is to use:

    $ git mergetool

Then be sure that all tests pass!

Then commit:

    $ git commit

So the result will be like that (automatic merging `c`)::

    A---B---C-------D     master
             \       \
              a---b---M   issue/11

### How to rebase

**If you have already made a pull request, please merge instead of rebasing.**

The final aim, that we want to obtain is::

    A---B---C---D           master
                 \
                  a---b     issue/11

The way to do it is first of all to merge local repository with the remote `uw-biorobotics/raven2`:

    $ git checkout master
    $ git pull

So we obtain::

    A---B---C---D       master
             \
              a---b     issue/11

Then::

    $ git checkout issue/11
    $ git rebase master

Note that this last one will require you to fix some merge conflicts if there are changes
to the same file in ``master`` and ``issue/11``. Open the file that it tells you is wrong,
fix the code with **>>>** and **<<<** around it to what it should be.

The best way to accomplish this is to use:

    $ git mergetool

Then be sure that all tests pass!

Then do:

    $ git add Raven-II/matrices/your_conflict_file
    $ git rebase --continue

(git rebase will also guide you in this).

### Merging vs Rebasing

It is important to note that since rebase rewrites history, it is possible to
lose data, and it makes it harder for people reviewing your code, because they
can no longer just look at the "new commits"; they have to look at everything
again, because all the commits are effectively new.

There are several advantages to merging instead of rebasing. Rebasing
reapplies each commit iteratively over master, and if the state of the files
changed by that commit is different from when it was originally made, the
commit will change. This means what you can end up getting commits that are
broken, or commits that do not do what they say they do (because the changes
have been "rebased out"). This can lead to confusion if someone in the future
tries to test something by checking out commits from the history. Finally,
merge conflict resolutions can be more difficult with rebasing, because you
have to resolve the conflicts for each individual commit. With merging, you
only have to resolve the conflicts between the branches, not the commits.  It
is quite common for a merge to not have any conflicts but for a rebase to have
several, because the conflicts are "already resolved" by later commits.

Merging keeps everything intact. The commits you make are exactly the same,
down to the SHA1 hash, which means that if you checkout a commit from a merged
branch, it is exactly the same as checking it out from a non-merged branch.
What it does instead is create a single commit, the merge commit, that makes
it so that the history is both master and your branch.  This commit contains
all merge conflict resolution information, which is another advantage over
rebasing (all merge conflict resolutions when rebasing are "sifted" into the
commits that caused them, making them invisible).

### Changing of commit messages

The only time when it is recommended to rebase instead of merge is when you
need to edit your commit messages, or remove unnecessary commits.

Note, it is much better to get your commit messages right the first time.  See
the section on writing good commit messages above.

Consider these commit messages::

    $ git log --oneline
    7bbbc06 bugs fixing
    4d6137b some additional corrections.
    925d88fx sequences base implementation.


Then run *rebase* command in interactive mode::

    $ git rebase --interactive 925d88fx

Or you can use other ways to point to commits, e.g. *`git rebase --interactive HEAD^^`*
or *`git rebase --interactive HEAD~2`*.

A new editor window will appear (note that order is reversed with respect to the `git log` command)::

    pick 4d6137b some additional corrections.
    pick 7bbbc06 bugs fixing

    # Rebase 925d88f..7bbbc06 onto 925d88f
    #
    # Commands:
    #  p, pick = use commit
    #  r, reword = use commit, but edit the commit message
    #  e, edit = use commit, but stop for amending
    #  s, squash = use commit, but meld into previous commit
    #  f, fixup = like "squash", but discard this commit's log message

To edit a commit message, change *pick* to *reword* (or on old versions of
git, to *edit*) for those that you want to edit and save that file.

To squash two commits together, change *pick* to *squash*. To remove a commit,
just delete the line with the commit.

To edit a commit, change *pick* to *edit*.

After that, git will drop you back into your editor for every commit you want to reword,
and into the shell for every commit you wanted to edit:

    $ (Change the commit in any way you like.)
    $ git commit --amend -m "your new message"
    $ git rebase --continue

For commits that you want to edit, it will stop. You can then do:

    $ git reset --mixed HEAD^

This will "uncommit" all the changes from the commit. You can then recommit
them however you want. When you are done, remember to do:

    $ git rebase --continue

Most of this sequence will be explained to you by the output of the various commands of git.
Continue until it says:

    Successfully rebased and updated refs/heads/master.

If at any point you want to abort the rebase, do:

   $ git rebase --abort

**Warning**: this will run ``git reset --hard``, deleting any uncommitted
changes you have. If you want to save your uncommitted changes, run ``git
stash`` first, and then run ``git stash pop`` when you are done.

## Reviewing patches

Coding's only half the battle in software development: our code also has to be
thoroughly reviewed before release. Reviewers thus are an integral part of the
development process. Note that you do *not* have to have any special pull
or other privileges to review patches: anyone with Python on his/her computer
can review.

Pull requests (the preferred avenue for patches) for Raven-II are located
[here](https://github.com/uw-biorobotics/raven2/pulls). Feel free to view any open
pull request. Each contains a Discussion section for comments, Commits section
for viewing the author's commit files and documentation, and Diff section for
viewing all the changes in code. To browse the raw code files for a commit, select
a commit in the Commits section and click on the "View file" link to view a file.

If you wish to help in the review process, you can download the patch and then try to run the different commands in the test document. 

In the Discussion section, you can add a comment at the end of the list, or you can click on individual lines of code and add a comment there.
Note that line comments tend to become invisible as amendments to the pull request change or remove the lines. The comments are not lost, just a mouse click away, but will not be readily visible anymore.

When discussing patches, be polite and stick to the point of the patch.
GitHub has published [an excellent set of guidelines for pull requests](https://github.com/blog/1943-how-to-write-the-perfect-pull-request); it is recommended reading for reviewers as well as coders.

### Manual testing

If you prefer to test code manually, you will first have to set up your
environment as described in the Workflow process section. Then, you need to
obtain the patched files. If you're reviewing a pull request, you should get
the requested branch into your Raven-II folder. Go into your folder and execute
("username" being the username of the pull requester and "branchname" being the git branch of the pull request)::

    $ git remote add "username" git://github.com/"username"/raven2.git
    $ git fetch "username"
    $ git checkout -b "branchname" "username"/"branchname"

Then try and execute the code on a Raven-II. If there are any problems, notify the author in the pull request by commenting.

### Requirements for inclusion

A pull request or patch must meet the following requirements during review
before being considered as ready for release.

- All tests must pass.
    - Rationale: We need to make sure we're not releasing buggy code.
    - If new features are being implemented and/or bug fixes are added,
      tests should be added for them as well.
- The reviews (at least 1) must all be positive.
    - Rationale: We'd like everyone to agree on the merits of the patch.
    - If there are conflicting opinions, the reviewers should reach a consensus.

