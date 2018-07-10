This is a fork of http://github.com/lightningnetwork/lnd

Due to the way go does dependency management with full paths, the simplest way to work on a fork is to [update the remotes for the git repository](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html), which is what we recommend.

We use `upstream` to refer to http://github.com/lightningnetwork/lnd, and `origin` to refer to this fork, http://github.com/kinesis-network/lnd.

That means when you are first getting started, you should clone from http://github.com/lightningnetwork/lnd, then update your remotes, and then pull from origin.

### Steps for setup

- Install go w/ `brew install go`
- Make sure that `GOPATH` is set in your `bash_profile/zshrc/bashrc`
- add gopath/bin to your PATH var in bash_profile/zshrc/bashrc with `export PATH=$PATH:$GOPATH/bin`
- Run the script below to load lnd into your GOPATH, install LND, and setup the correct github remotes

```
mkdir -p $GOPATH/src/github.com/lightningnetwork/lnd
cd $GOPATH/src/github.com/lightningnetwork/lnd
git clone https://github.com/kinesis-exchange/lnd .
git remote add upstream https://github.com/lightningnetwork/lnd
make 
make install
```


You can now access the repo at `cd $GOPATH/src/lightningnetwork/lnd`
- download lnd to gopath `go get github.com/lightningnetwork/lnd`
- change the remote with git remote delete origin`