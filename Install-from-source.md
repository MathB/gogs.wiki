## Dependencies

### Overall

- [Go Programming Language](http://golang.org): Version >= 1.1

### Third-party packages

- [github.com/codegangsta/martini](https://github.com/codegangsta/martini)
- [github.com/martini-contrib/sessions](https://github.com/martini-contrib/sessions)
- [github.com/lunny/xorm](https://github.com/lunny/xorm)

### Install

```
# Download main program and dependencies
$ go get -u -d github.com/gogits/gogs

# Check update of gopm
$ gopm update -v

# Install dependencies and build main program
$ cd $GOPATH/src/github.com/gogits/gogs
$ gopm build -v
```

Or

```
# Download and install dependencies
$ go get -u github.com/gogits/gogs

# Build main program
$ cd $GOPATH/src/github.com/gogits/gogs
$ go build
```

Now, the Gogs server is ready to run on your machine!

- For developers, you can enable live compile by executing `bee run` in the Gogs source folder
 - Install [bee](https://github.com/beego/bee) tool: `go get -u github.com/beego/bee`
- For deployment, just use `./gogs web`

See [Configuration](Configuration) to go further.