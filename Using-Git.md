# Prerequisites

* [Install Git](https://git-scm.com/downloads)

* Optionally [setup SSH keys](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh).  This will prevent the need to enter a password every time you use git.

# Clone with git 

Not using SSH keys:

`git clone https://github.com/eliranwong/UniqueBible.git`

If using SSH keys:

`git clone git@github.com:eliranwong/UniqueBible.git`

# Setting up UBA

```
cd UniqueBible
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
python3 uba.py
```

# Running UBA

```
cd UniqueBible
source venv/bin/activate
python3 uba.py
```

# Updating to the latest code

Run `git pull`

# Reverting to a previous version
 
Sometimes, the latest code has a bug in it and it would not start the app.  Then you can go back to a previous version of the code.  

1. Find the version you want to revert back to

Run `git log` to look at code history.  Copy the commit id you revert back to.

Example:

`
UniqueBible (master) $ git log

commit ae2fc86ccc3abc198cb090758e75d2bfc3275100
Author: Tseng, Oliver <otseng@yahoo.com>
Date:   Sat Apr 24 11:00:30 2021 -0400

    Add open in study window option to verse click

commit 9e297c0fdef1daeb955d480c756b95fa5e66e749
Author: Eliran Wong <hkwebtech@gmail.com>
Date:   Fri Apr 23 18:13:34 2021 +0100

    ver 23.91; Fixed tagging multiple Strong's numbers in simple reading mode.

commit 845e13b983aa5edb3067284fd1550742a31f774f
Merge: 9415166 02d8fb9
Author: Eliran Wong <hkwebtech@gmail.com>
Date:   Fri Apr 23 18:02:45 2021 +0100

    Merge pull request #391 from otseng/master

    Fix second Strongs
`

Copy `845e13b983aa5edb3067284fd1550742a31f774f` to go back to the point where "Fix second Strongs" was made.

2. Checkout the code

Run `git checkout <commit id>`

Example:

```
> git checkout 845e13b983aa5edb3067284fd1550742a31f774f

Note: checking out '845e13b983aa5edb3067284fd1550742a31f774f'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.
```

Don't worry about the 'detached HEAD' message.  It just means you're not using the latest code.

3. To go back to the latest code, run `get checkout master`

## More info on git

[Git docs](https://git-scm.com/book/en/v2)


