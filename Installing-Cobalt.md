### Prerequisites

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

Fork the cobalt repositories to your own account:

  - https://github.com/cobalt-io/cobalt
  - https://github.com/cobalt-io/uoft-food-api
  - https://github.com/cobalt-io/uoft-building-api
  - https://github.com/cobalt-io/uoft-course-api
  - https://github.com/cobalt-io/uoft-scrapers
  - https://github.com/cobalt-io/user

```shell
mkdir cobalt-io && cd cobalt-io
git clone git@github.com:<user>/cobalt.git
git clone git@github.com:<user>/uoft-building-api.git
git clone git@github.com:<user>/uoft-course-api.git
git clone git@github.com:<user>/uoft-food-api.git
git clone git@github.com:<user>/uoft-scrapers.git
git clone git@github.com:<user>/user.git
```

### npm link repos to cobalt

This will create symlinks in `cobalt/node_modules` so changes in `uoft-building-api/`, `uoft-course-api/` are reflected immediately in `cobalt/node_modules`.

```shell
cd uoft-building-api/
npm link
cd ../uoft-course-api/
npm link
cd ../uoft-food-api/
npm link
cd ../user/
npm link

cd ../cobalt/
npm link uoft-building-api
npm link uoft-course-api
npm link uoft-food-api
npm link user
```

### Install npm dependencies

```shell
npm install
```

[node]: https://nodejs.org/
[nvm]: https://github.com/creationix/nvm
[mongo]: https://www.mongodb.org/
