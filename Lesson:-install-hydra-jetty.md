This lesson is known to work with hydra-head version 6.0.0.rc4.   
Please update this wiki to reflect any other versions that have been tested.
Note: This lesson is basically equivalent to the []() step in the RailsBridge Curriculum.

# Goals
* Install a copy of hydra-jetty, which includes pre-configured copies of Fedora and Solr

In order to use blacklight and hydra-head, you need an installation of Solr.  Additionally, hydra-head requires a copy of the Fedora repository.  We have created a package called hydra-jetty, which provides both of these within a Jetty Java application server.

# Steps
Install the hydra-jetty package by running:

```
git submodule add git://github.com/projecthydra/hydra-jetty.git jetty
```

This can be very slow (over 100Mb of download). So if you've got the hydra-jetty distribution already on a disk, you can instead type something like the following.  You'll have to put in the absolute path to hydra-jetty on your own machine.

```
git submodule add /Users/justin/hydra-jetty jetty
```

This will take a few moments.  When it's done you'll see the directory named ```jetty``` has been created.  We will ```cd jetty``` and then type ```git checkout new-solr-schema``` if it worked you should see:

```text
Branch new-solr-schema set up to track remote branch new-solr-schema from origin.
Switched to a new branch 'new-solr-schema'
```

Then we'll ```cd ..``` back into the project directory.

We should tell git to ignore any files added into the jetty directory. We do that by editing ```.gitmodules``` and adding the line ```  ignore = dirty```.  It should look like this:

```text
[submodule "jetty"]
    path = jetty
    url = /Users/justin/workspace/hydra-jetty
    ignore = dirty
```

# Next Step
Go on to [[Lesson: Add the Hydra Dependencies]] or return to the [[Dive into Hydra]] page.