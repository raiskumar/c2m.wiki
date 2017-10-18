## Pre-Requisite

Ensure that go is installed in the host/VM.

For Linux
If not done so download the installer and run below commands

`
$tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz`

`
$export PATH=$PATH:/usr/local/go/bin
`

For details, refer to [https://golang.org/doc/install](https://golang.org/doc/install)

## Checkout Project in your workspace
$git clone https://github.com/raiskumar/c2m.git

## Build and Generating executable
Now we are just a step away from compiling/building the go project for the given platform. Run below commands and you are done !
#### Download other package dependencies by running below command from your project directory
$go get ./...

#### Build
$go build

Once build is over, you will have an executable created in home directory with the project name i.e. c2m.

-- happy Couchbase profiling.