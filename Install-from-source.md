## Dependencies

### Overall

- [Go Programming Language](http://golang.org): Version >= Go 1.1
- [git](http://git-scm.com/)
- [libgit2](http://libgit2.github.com/): Release [0.20.0](https://github.com/libgit2/libgit2/tree/v0.20.0)

### Third-party packages

- [martini](https://github.com/codegangsta/martini)
- [martini-contrib/session](https://github.com/martini-contrib/sessions)
- [xorm](https://github.com/lunny/xorm)
- [git2go](https://github.com/libgit2/git2go): Commit [054268a63418b03892bfd4c6a509a0294660074b](https://github.com/libgit2/git2go/tree/054268a63418b03892bfd4c6a509a0294660074b)

### Install

```
# Download main program and dependencies
$ go get -u -d github.com/gogits/gogs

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