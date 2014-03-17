## Dependencies

### Overall

- [Go Programming Language](http://golang.org): Version >= 1.1

### Third-party packages

- [github.com/codegangsta/cli](https://github.com/codegangsta/cli)
- [github.com/codegangsta/martini](https://github.com/codegangsta/martini)
- [github.com/martini-contrib/render](https://github.com/martini-contrib/render)
- [github.com/martini-contrib/sessions](https://github.com/martini-contrib/sessions)
- [github.com/Unknwon/com](https://github.com/Unknwon/com)
- [github.com/Unknwon/cae](https://github.com/Unknwon/cae)
- [github.com/Unknwon/goconfig](https://github.com/Unknwon/goconfig)
- [github.com/dchest/scrypt](https://github.com/dchest/scryp)
- [github.com/go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) or [github.com/lib/pq](https://github.com/lib/pq)
- [github.com/lunny/xorm](https://github.com/lunny/xorm)

### Install

```
# Check update of gopm
$ gopm update -v

# Download and build binary
$ gopm bin -u -v gogs path/to/anywhere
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