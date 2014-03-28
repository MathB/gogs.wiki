To explore more awesome features of Gogs, you need to fully understand its configuration, and this section will definitely lead you from nothing to everything.

Before we get started, make sure you know any change of configuration should be made in `custom/conf/app.ini` rather than `conf/app.ini`.

## Overall

- `APP_NAME`: Application name of server, change to whatever you want.
- `APP_LOGO`: The logo image path corresponding to `public` directory.
- `RUN_USER`: The system user requires to run, we recommend to be `git`; however, change to whatever your user name is if you run the server in your personal computer. Server may crash due to not set this value properly.
- `RUN_MODE`: For performance and other purpose, change this to `prod` when deploy to production environment.

## Repository

## Server

## Database

## Security

## Service

## Mailer

## Cache

## Session