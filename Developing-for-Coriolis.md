## Setting up and running a local version of Coriolis

### Environment setup
It is recommended to place both coriolis and coriolis-data into a shared folder. As an example `edcd` is chosen in this case. It is not mandatory to do so and it is not mandatory to create the variable `CORIOLIS_BASE`.

    CORIOLIS_BASE=~/edcd
    export CORIOLIS_BASE
    mkdir -p $CORIOLIS_BASE

### Obtain both repositories

Note that if you want to carry out development for Coriolis you should fork both of the repositories named below and use your own copy for edits.

    (cd $CORIOLIS_BASE && git clone https://github.com/edcd/coriolis-data.git)

    (cd $CORIOLIS_BASE && git clone https://github.com/edcd/coriolis.git)

### Set up node dependencies

    (cd $CORIOLIS_BASE/coriolis-data && npm install)

    (cd $CORIOLIS_BASE/coriolis && npm install)

### Start local coriolis

    (cd $CORIOLIS_BASE/coriolis && npm start)

At this point you should be able to access your local installation of Coriolis at http://localhost:3300/

## Changing coriolis-data

### Editing Coriolis data

Coriolis is developed using the [Flow](http://nvie.com/posts/a-successful-git-branching-model/) model. In short create a "feature/*myfeature*" branch off of the "develop" branch for your work.

Edit the data as required.  Note that Coriolis IDs are not auto-generated so if you are adding new modules or similar you will need to manually find unused IDs for them.

Once you have completed your edits you need to compile them:

    (cd $CORIOLIS_BASE/coriolis-data && npm start)

test them and check for no errors:

    (cd $CORIOLIS_BASE/coriolis-data && npm test)

and install them in your local coriolis installation:

    (cd $CORIOLIS_BASE/coriolis && npm install ../coriolis-data)

then you can start your local coriolis instance with the updated data:

    (cd $CORIOLIS_BASE/coriolis && npm start)

When done, merge your work back into the "develop" branch with the `--no-ff` flag (or raise a PR if you don't have write access).

### Editing Coriolis

Coriolis is developed using the [Flow](http://nvie.com/posts/a-successful-git-branching-model/) model. In short create a "feature/*myfeature*" branch off of the "develop" branch for your work.

Once you have completed your edits you can start your local coriolis instance with the updated code:

    (cd $CORIOLIS_BASE/coriolis && npm start)

Test your edits and check for no errors:

    (cd $CORIOLIS_BASE/coriolis && npm test)

When done, merge your work back into the "develop" branch with the `--no-ff` flag (or raise a PR if you don't have write access).