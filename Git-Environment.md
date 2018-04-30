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

    Raven2 master$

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


For more information about GitHub forking and tuning see: [1 pull](http://help.github.com/pull-requests/), [2 fork](http://help.github.com/fork-a-repo/) or [3 linux setup](http://help.github.com/linux-set-up-git/) or [4 git-scm](https://git-scm.com)