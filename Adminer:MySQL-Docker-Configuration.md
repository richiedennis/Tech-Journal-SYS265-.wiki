Prerequisites: 
* Have a system that is connected to the internet with a proper hostname, etc. 
* Docker and docker-compose should be installed

1. Create an empty directory. Name it whatever you please.
2. CD into said directory.
3. Create a file called _docker-compose.yml_ for the Adminer and MYSQL services and populate with the following (The MYSQL credentials can be whatever you want):

version: '3.1'
services:
  adminer:
    image: adminer
    restart: always
    ports:
      - 8080:8080
  db:
    image: mysql:5.6
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example
      MYSQL_DATABASE: adminer
      MYSQL_USER: richard
      MYSQL_PASSWORD: password1

4. After saving the file, while in the directory, run the command _docker-compose up -d_
5. Run the command _docker ps_ to make sure the images are running
6. Browse to the website with the proper port and you should get a prompt letting you know it worked!

Link to source: https://hub.docker.com/_/adminer