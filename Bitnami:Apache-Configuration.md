1. Create an empty directory. Name it whatever you please.
2. CD into said directory.
3. Create a file called _docker-compose.yml_ for the Apache Service and populate with the following:
version: '2'

services:
  apache:
    image: 'bitnami/apache:latest'
    ports:
      - '80:8080'
      - '443:8443'
    volumes:
      - /path/to/app:/app

4. While in the directory, run the command _docker-compose up -d_
5. Browse to the website with the proper port and you should get a prompt letting you know it worked!`