## Dependencies

- Web Framework: [github.com/codegangsta/martini](https://github.com/codegangsta/martini)
- UI Framework: [TODC Bootstrap](http://todc.github.io/todc-bootstrap/)
- ORM: [github.com/lunny/xorm](https://github.com/lunny/xorm)
- Database Driver: [github.com/go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) + [github.com/mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) + [github.com/lib/pq](https://github.com/lib/pq)
- Git Binding: [github.com/libgit2/git2go](https://github.com/libgit2/git2go)

## Directory Structure

- conf - configuration files
- models   -  business logics
- public   -  static web elements: CSS, JS, images, fonts
- routers - controller logics
- templates    -  web templates
- utils - helper functions and methods
* data     -  repositories root

## Roadmap

Version 0.1
* Register User
* User Login
* Create public repository
* Fork public repository
* Delete public repository
* List repository dirs and files
* Settings: public key
* Git/ssh protocol supports

Version 0.2
* Online Markdown Editor
* Https protocol supports
* Repository search
* User search
* Create orignaziation
* Message center

