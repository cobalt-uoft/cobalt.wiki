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

Fork the cobalt repository to your own account:

  - https://github.com/cobalt-io/cobalt

```shell
mkdir cobalt-io && cd cobalt-io
git clone git@github.com:<user>/cobalt.git
```

### Install npm dependencies

```shell
cd cobalt && npm install
```

[node]: https://nodejs.org/
[nvm]: https://github.com/creationix/nvm
[mongo]: https://www.mongodb.org/
