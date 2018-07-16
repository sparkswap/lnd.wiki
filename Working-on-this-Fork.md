This is a fork of http://github.com/lightningnetwork/lnd

Due to the way go does dependency management with full paths, the simplest way to work on a fork is to [update the remotes for the git repository](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html), which is what we recommend.

We use `upstream` to refer to http://github.com/lightningnetwork/lnd, and `origin` to refer to this fork, http://github.com/kinesis-network/lnd.

That means when you are first getting started, you should clone from http://github.com/lightningnetwork/lnd, then update your remotes, and then pull from origin.

### Steps for setup

- Install go w/ `brew install go`
- Make sure that `GOPATH` is set in your `bash_profile/zshrc/bashrc` (`export GOPATH=$HOME/go`)
- add gopath/bin to your PATH var in bash_profile/zshrc/bashrc with `export PATH=$PATH:$GOPATH/bin`
- Run the script below to load lnd into your GOPATH, install LND, and setup the correct github remotes


NOTE: This script requires ssh auth with github

```
mkdir -p $GOPATH/src/github.com/lightningnetwork/lnd
cd $GOPATH/src/github.com/lightningnetwork/lnd
git clone git@github.com:kinesis-exchange/lnd.git .
git remote add upstream git@github.com:lightningnetwork/lnd.git
make 
make install
```


You can now access the repo at `cd $GOPATH/src/lightningnetwork/lnd`

### Using a branch w/ our other applications

Our docker setup currently uses Docker's internal image storage. Any changes made to the lnd repo will require the rebuilding of images for the lnd-engine.

In order to test your new lnd branch w/ the kinesis exchange you will need to do the following steps:

1. Make and push a branch to `kinesis-exchange/lnd`
2. On the lnd-engine, Change the `LND_VERSION` variable in the `build-images.sh` file to your custom branch
3. Run `npm run build-images`
4. restart all containers for your specific project with `docker-compose up -d --force-recreate`