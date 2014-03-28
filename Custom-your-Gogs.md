To explore more awesome features of Gogs, you need to fully understand its configuration, and this section will definitely lead you from nothing to everything.

Before we get started, make sure you know any change of configuration should be made in `custom/conf/app.ini` rather than `conf/app.ini`.

If you see anything like `%(X)s`, it's the feature powered by [goconfig](https://github.com/Unknwon/goconfig) for reading value recursively.

## Overall

- `APP_NAME`: Application name of server, change to whatever you want.
- `APP_LOGO`: The logo image path corresponding to `public` directory.
- `RUN_USER`: The system user requires to run, we recommend to be `git`; however, change to whatever your user name is if you run the server in your personal computer. Server may crash due to not set this value properly.
- `RUN_MODE`: For performance and other purpose, change this to `prod` when deploy to production environment.

## Repository

- `ROOT`: Root path of repositories that will be stored for all users.

## Server

- `DOMAIN`: Domain name of your server.
- `ROOT_URL`: Cut out the port number if you deploy Gogs in public domain.
- `HTTP_PORT`: HTTP port you want Gogs server to listen.

## Database

## Security

- `INSTALL_LOCK`: 

## Service

## Mailer

## Cache

## Session