Slayer provides docker support out of the box. Make sure you have docker and docker-compose installed.

Now get the slayer project on your local machine by either cloning phalconslayer/slayer repository (no composer required), or (by using `composer create-project phalconslayer/slayer --prefer-dist <folder name>`)

Then `cd` into root directory of the project and execute `docker-compose up --build` (you can ignore the `--build` after the first time)

Visit localhost:8082 (automatically taken from `SERVE_PORT` variable in `.env` file). And you should see welcome page.

You can also connect to mysql database on default port (127.0.0.1:3306) to connect via command line, execute `mysql -h 127.0.0.1 -u root -p` (since it's running on docker, we should connect via IP instead of socket)

Docker support uses existing `.env` file.

