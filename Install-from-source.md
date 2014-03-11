## Dependencies

### Overall

- [Go Programming Language](http://golang.org): Version >= Go 1.1
- [libgit2](http://libgit2.github.com/): Release [0.20.0](https://github.com/libgit2/libgit2/tree/v0.20.0)

### Third-party packages

- [martini](https://github.com/codegangsta/martini)
- [martini-contrib/session](https://github.com/martini-contrib/sessions)
- [git2go](https://github.com/libgit2/git2go): Commit [054268a63418b03892bfd4c6a509a0294660074b](https://github.com/libgit2/git2go/tree/054268a63418b03892bfd4c6a509a0294660074b)

### Install

```
gopm bin -u github.com/gogits/gogs path/to/your/location
```

Or

```
# Download and install dependencies
$ go get -u github.com/codegangsta/martini
$ go get -u github.com/martini-contrib/sessions
$ go get -u github.com/libgit2/git2go # This will certainly fail

$ go get -u github.com/gogits/logs
$ go get -u github.com/gogits/binding

# Change git2go version and re-install
$ cd $GOPATH/src/github.com/libgit2/git2go
$ git checkout 054268a63418b03892bfd4c6a509a0294660074b
$ go install -v

# Download and install main program
$ go get github.com/gogits/gogs
$ cd $GOPATH/src/github.com/gogits/gogs
$ go install -v && go build
```

Now, the Gogs server is ready to run on your machine!

- For developers, you can enable live compile by executing `bee run` in the Gogs source folder
 - Install [bee](https://github.com/beego/bee) tool: `go get -u github.com/beego/bee`
- For deployment, just use `./gogs web`

See [Configuration] (Configuration) to go further.