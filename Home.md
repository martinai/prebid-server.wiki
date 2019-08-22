## New Development
When you clone the repo, you must use `dep ensure` to install packages. Dep installation instructions can be found [here](https://golang.github.io/dep/docs/installation.html).

To test your changes, run `go build .` to rebuild, then `./validate.sh` to run the tests.

## Updates
If part of our API changes, you need to check and update the following locations.

The bidder url must be changed in `/config/config.go` and `/adapters/martinai/martinai_test.go`. The cookie sync url must be changed in `/config/config.go` and `/adapters/martinai/usersync_test.go`.

If the request or response format changes, you must change the test samples in `/adapters/martinai/martinaitest` and the `MakeRequests` and `MakeBids` functions in `/adapters/martinai/martinai.go`.

## Cautions
The tests in `/adapters/martinai/martinaitest` are unit tests, just inputs and expected outputs of the `MakeRequests` and `MakeBids` functions. They do not test the integration between prebid and our bidder. If the interface changes, they may break.