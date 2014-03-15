## Dependencies

- Web Framework: [github.com/codegangsta/martini](https://github.com/codegangsta/martini)
- UI Framework: [TODC Bootstrap](http://todc.github.io/todc-bootstrap/)
- ORM: [github.com/lunny/xorm](https://github.com/lunny/xorm)
- Database Driver: [github.com/go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) + [github.com/mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) + [github.com/lib/pq](https://github.com/lib/pq)

## Directory Structure

```
/conf - configuration files
  /gitignore - .gitignore files for supported languages
  /license - license files for supported licenses
/models -  business logics
/modules - helper modules
  /auth - authorization and forms
  /base - base functions and types
  /log - log wrapper of gogits/log
  /middleware - custom middlewares  
- public   -  static web elements: CSS, JS, images, fonts
- routers - controller logics
- templates    -  web templates
- data     -  repositories root
```

