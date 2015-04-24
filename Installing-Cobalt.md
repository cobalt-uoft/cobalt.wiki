### Fork & clone repositories

```shell
git clone git@github.com:<user>/cobalt.git
```


### Node.js & MongoDB

  - [Node.js][node] ^0.12.0 ([nvm][] recommended)
  - [MongoDB][mongo] ^3.0.2

    OS X:

    ```shell
    brew update
    brew install mongodb
    sudo mkdir /data/db
    sudo chmod -R 777 /data
    mongod  # Launch MongoDB
    ```

### npm dependencies

```shell
npm install
```

[node]: https://nodejs.org/
[nvm]: https://github.com/creationix/nvm
[mongo]: https://www.mongodb.org/
