### Node.js & MongoDB

  - [Node.js][node] ^0.12.0 ([nvm][] recommended)
  - [MongoDB][mongo] ^3.0.2

    OS X:

    ```shell
    brew update
    brew install mongodb
    sudo mkdir -p /data/db
    sudo chmod -R 777 /data
    mongod  # Launch MongoDB
    ```

### Fork & clone repositories

```shell
cd cobalt-io/
git clone git@github.com:<user>/cobalt.git
git clone git@github.com:<user>/uoft-building-api.git
git clone git@github.com:<user>/uoft-course-api.git
git clone git@github.com:<user>/uoft-food-api.git
git clone git@github.com:<user>/user.git
git clone git@github.com:<user>/uoft-scrapers.git
```

### npm link repos to cobalt

```shell
cd cobalt-io/uoft-building-api/
npm link
cd cobalt-io/uoft-course-api/
npm link
cd cobalt-io/uoft-food-api/
npm link
cd cobalt-io/user/
npm link

cd cobalt-io/cobalt/
npm link uoft-building-api
npm link uoft-course-api
npm link uoft-food-api
npm link user
```

### npm dependencies

```shell
npm install
```

[node]: https://nodejs.org/
[nvm]: https://github.com/creationix/nvm
[mongo]: https://www.mongodb.org/
