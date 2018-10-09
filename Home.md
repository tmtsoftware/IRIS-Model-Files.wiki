# WIKI PAGE DEPRECATED

For the correct current software documentation, please refer to https://github.com/tmtsoftware/IRISSoftware/ (and specifically `README.md` and links therein).


# Welcome to the IRIS-Model-Files wiki!

This repository is an IRIS team clone of the IRIS subsystem model files. Modifications should be approved internally via pull requests within this clone. Once completed, pull requests to the upstream TMT repository are used to release changes. For details of the branch structure and workflow, see [development workflow](#development-workflow). It is also worth reading over the [Workflow for ICD Framework Documents](https://github.com/tmt-icd/ICD-Model-Files/blob/master/Workflow.md), which describes the relationship between model files and the Framework Documents that are written in Word.

## Current status of IRIS component model files
Here is the latest model file status.  Please feel free to improve this table.

 Subsystem | Assembly | publish | subscribe | command 
---|---|:---:|:---:|:---:
CSRO | csro | X | | X
CSRO | csro-env | X | X | X
CSRO | oiwfs-adc | X | X | X
CSRO | oiwfs-detector |  |  | X
CSRO | oiwfs-poa |  | X | X
CSRO | rotator  | X | X | X
Imager | adc | X | X | X
Imager | coldstop | X | X | X
Imager | detector | X | X | X
Imager | filter |X | X | X
Imager | odgw |  | X | X
Imager | pupilview | X | X | X
IFS | detector | X | - | X 
IFS | scale | X | - | X 
IFS | spectral-res | X | - | X 
SC | cryotemp | X | - | X 
SC | pressure | X | - | X  
SC | window-heater | X | - | X 
EL | ambient-temp | X | - | X 
EL | cabinet-env | X | - | X 
EL | power | X | - | X 
ICI | IS | X | X | X 
ICI | irisgui | | |  
DRS | drs | | |  

## development workflow

The **master** branch of this repository is intended to track the **master** branch of the corresponding upstream TMT repository. New work should generally occur in branches off of master. To facilitate internal team review, pull requests should be issued *one at a time* to the **staging-master** branch. Once accepted by the team, pull requests are issued to the upstream TMT repository from this branch.

### initial setup of local working clone

Clone from the IRIS fork of the repository (you will need access to the IRIS team of the tmtsoftware GitHub organization), and set the TMT clone as as an upstream remote:
```
$ git clone git@github.com:tmtsoftware/IRIS-Model-Files.git
$ cd IRIS-Model-Files
$ git remote add upstream https://github.com/tmt-icd/IRIS-Model-Files.git
$ git remote -v
origin	git@github.com:tmtsoftware/IRIS-Model-Files.git (fetch)
origin	git@github.com:tmtsoftware/IRIS-Model-Files.git (push)
upstream	https://github.com/tmt-icd/IRIS-Model-Files.git (fetch)
upstream	https://github.com/tmt-icd/IRIS-Model-Files.git (push)
```

### create a branch for new work

Pull in any recent updates from the **master** branch at TMT into the local **master**, and create the branch:
```
$ git fetch upstream
$ git checkout master
$ git merge upstream/master
$ git checkout -b newfeature
```

### issue a pull request for internal review

First, check for any new upstream changes to the **master** branch at TMT and merge them into our **newfeature** branch (assuming that's the one we are currently working on). Doing this step now will make the pull request to TMT go smoother as we will be able to catch/rectify merge conflicts early:

```
$ git fetch upstream
$ git merge upstream/master
```

Then, our local **newfeature** branch must be pushed to the IRIS (origin) repository:
```
$ git push -u origin newfeature
```

You should now be able to locate the branch on GitHub from the [main repository page](https://github.com/tmtsoftware/IRIS-Model-Files) in the branch pull-down menu near the top left. Next, click on "New Pull Request" beside it. You need to set up the correct source and recipient branches for the pull request. Change **base fork** to our fork, **tmtsoftware/IRIS-Model-Files**. It will now show two pull-down menus for the recipient (base) and source (compare) branches. The base branch should be set to **staging-master**, and the compare branch should be the **newfeature** branch.

When you create the pull request, follow these guidelines for the description:

* Provide a brief but meaningful description of the changes.

* Indicate which people and/or components are affected by the changes to flag who should be signing-off on the changes before we sent them to TMT.

* If an external subsystem is involved, there should be a parallel pull request in the relevant subsystem model repository. If this is the case, include a hyperlink to that pull request (ideally, reviewers should consider both pull requests simultaneously).

If, in the process of the review, further changes in the branch are required, they may simply be added to the **newfeature** branch. Once pushed to the team copy of the repository, new commits will automatically appear in the pull request:

```
$ git add [changed files]
$ git commit -m "Responding to review comments from janedoe"
$ git push
```

### issue a pull request to TMT

When the review is complete, issue a pull request from the IRIS **staging-master** branch to the TMT **master** branch. Again, navigate to [main repository page](https://github.com/tmtsoftware/IRIS-Model-Files) and click on "New Pull Request". Ensure that base fork and base are set to **tmt-icd/IRIS-Model-Files** and **master**, and head fork/compare are set to **tmtsoftware/IRIS-Model-Files** and **staging-master**. Again, provide succinct and useful information to help assess our proposed changes.

Since we have write access, we should accept the pull request ourselves (later TMT has a separate process to publish changes to their own private repository).

Once accepted, the following are probably good ideas:

* Update the IRIS team clone **master** branch to match TMT (though not really necessary since we merge in changes from TMT **master** both prior to initial creation of the feature branch, as well as part of the pull request procedure described above):
```
$ git fetch upstream
$ git checkout master
$ git merge upstream/master
$ git push
```
* Delete the **newfeature** branch in the team copy of the repo to minimize clutter. Navigate to the [main repository page](https://github.com/tmtsoftware/IRIS-Model-Files). Near the top is a horizontal bar with the following links: "# commits", "# branches", "# releases", and "# contributors". Click on "# branches", locate **newfeature**, and then click on the garbage can icon to its right.
* If you also wish to delete the branch in your local clone:
```
$ git branch -D newfeature
```