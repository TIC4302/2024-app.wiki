## Building application locally in VM
* Launch the terminal in the VSCode and enter the command.
  ```
  python3 chaimtube.py
  ```

 > ❗️ Note that when we try to login using the credentials the app fails because backend database is not configured. 

### Configuring the database
* Check if the mysql service is active in the VM using the command below
  ```
  sudo service mysql status
  ```
* Configure mysql service secure using the command below
  ```
  sudo mysql_secure_installation
  ```
  _At the beginning, press "enter"/"return" for root password, "n" for all options, during the configuration set root password as **pass** in the configuration when asked or root password._
* Access mysql service with root credentials 
  ```
  mysql -u root -p
  ```
* In the mysql console create a database "chaimtube" using the query given below 
  ```
  MariaDB [(none)]> CREATE DATABASE chaimtube;
  ```
* Exit the mysql console using the command
  ```
  MariaDB [(none)]> exit
  ```
* Import the file `database.sql` to your database using the command below 
  ```
  mysql -u root -p chaimtube < database.sql
  ```
  _It will prompt for root password, enter the root password to successfully import the root password_

* Now we can successfully launch the application using the command 
  ```
  python3 chaimtube.py
  ```

## Building the Docker Image
> In latest version of github repository the files are already restructured and `Dockerfile` is added. You can directly build using the `docker-compose` command.

* Let us restructure the `app` folder contents as shown below 
  ```
  app
   |- web
       |- static
          |- images
          |- style.css
       |- templates
   |- db 
  ```
* Create a new file with name `Dockerfile` in `web` subfolder
* Enter the following contents below in the Dockerfile 
  ```
  FROM python:latest

  COPY /requirements.txt .
  RUN pip install -r requirements.txt
  RUN mkdir video
  COPY / .

  CMD python chaimtube.py
  ```
* Similarly create a `Dockerfile` in `db` subfolder and enter the following contents
  ```
  FROM mariadb:latest

  COPY database.sql docker-entrypoint-initdb.d/
  ```
* Create another file `db.env` to configure the sql docker image during runtime and enter the following command
  ```
  MYSQL_DATABASE=chaimtube
  MYSQL_ROOT_PASSWORD=changeme
  ```
* Finally to bring up the whole web application create a `docker-compose.yml` in the root folder.
  ```
  version: '3'

  services:
    db:
      container_name: chaimtube_db
      build: app/db/.
      ports:
        - 3306:3306
      env_file:
        - app/db/db.env
      networks:
        - project

     app:
      container_name: chaimtube_app
      build: app/web/.
      depends_on:
        - db
      ports:
        - 5000:5000
      networks:
        - project

  networks:
    project:
  ```

* Use the command below to build the application using docker 
  ```
  sudo docker-compose -f docker-compose.yml up --build -d
  ```
