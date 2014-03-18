## Configuration

### Starter configuration(for just try)

Here is the minimal steps for starters(require **MySQL** and **git**):

1. Create file `custom/conf/app.ini`.
2. Add key `RUN_USER` and set value to yours.
3. Add key `database -> USER` and set value to your database user name.
4. Add key `database -> PASSWD` and set value to your database password(skip this if no password).

Sample starter configuration file:
 
```
RUN_USER = jiahuachen

[database]
USER = root
PASSWD = root
```

Yes, that's all. Let's [run](https://github.com/gogits/gogs/wiki/Configuration-and-run#run-gogs-server) it.

### Default configuration

The default configuration is saved in `conf/app.ini`, you do **NOT** need to edit it at all.

### Custom configuration

So how to do custom configuration if you are not allowed to edit `conf/app.ini`? Well, create `custom/conf/app.ini` then! Overwrite corresponding key in corresponding section in `custom/conf/app.ini`.

For example, to change the root path of where repository raw data being stored, add something like follows:

```
RUN_USER= jiahuachen
```

Of course, you want to change database setting as well:

```
[database]
PASSWD = root
```

### Why are we doing this?

Yes, why don't you just edit `conf/app.ini`? The reason is that to keep your custom configuration safe:

- For people who install from binary, every time after you ship the program, can just simply copy and paste without re-configuring anything.
- For people who install from source, we've ruled out the `custom/conf/app.ini` in `.gitignore` so it will not cause changes in version control which you have to do batch of other stuff before updating.

## Run Gogs server

- For developers, you can enable live compile by executing `bee run` in the Gogs source folder
 - Install [bee](https://github.com/beego/bee) tool: `go get -u github.com/beego/bee`
- For deployment, just use `./gogs web`