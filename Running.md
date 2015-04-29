### Populating the MongoDB collections

Cobalt collects UofT information from various web sources automatically, using a series of Python scripts. It then populates various collections in MongoDB. To run the scripts, ensure that you have correctly set the configuration variables, and then execute `main.py`.

  - OS X:

    ```shell
    cd uoft-scrapers && python3 main.py
    ```

### Installing and configuring Foreman

We recommend using foreman to run the Cobalt web server. Ensure you have created a file named `.env` in `/cobalt` and then edit it according to the example `.env.example`.

  - OS X

    ```shell
    npm install -g foreman
    ```

### Starting the web server

  - OS X
    
    ```shell
    nf start web
    ```