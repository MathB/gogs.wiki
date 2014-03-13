## Dependencies

### Overall

- [Go Programming Language](http://golang.org): Version >= 1.1

### Third-party packages

- [github.com/codegangsta/martini](https://github.com/codegangsta/martini)
- [github.com/martini-contrib/sessions](https://github.com/martini-contrib/sessions)
- [github.com/lunny/xorm](https://github.com/lunny/xorm)
- [github.com/libgit2/git2go](https://github.com/libgit2/git2go): Commit [054268a63418b03892bfd4c6a509a0294660074b](https://github.com/libgit2/git2go/tree/054268a63418b03892bfd4c6a509a0294660074b)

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
# Download main program and dependencies
$ go get -u -d github.com/gogits/gogs

# Change git2go version
$ cd $GOPATH/src/github.com/libgit2/git2go
$ git checkout 054268a63418b03892bfd4c6a509a0294660074b

# Install dependencies and build main program
$ cd $GOPATH/src/github.com/gogits/gogs
$ go install -v && go build
```

Now, the Gogs server is ready to run on your machine!

- For developers, you can enable live compile by executing `bee run` in the Gogs source folder
 - Install [bee](https://github.com/beego/bee) tool: `go get -u github.com/beego/bee`
- For deployment, just use `./gogs web`

See [Configuration](Configuration) to go further.