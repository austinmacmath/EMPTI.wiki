This page describes how to quickly deploy EMPTI locally and play with its features as a participant. 

## Requirements
* [Docker](https://www.docker.com/)
* [pgAdmin](https://www.pgadmin.org/) (optional)

## Steps
1. Clone this repo.
2. From within the repo, run `docker-compose up`
3. Navigate to [localhost:3000](http://localhost:3000) in your browser to start using EMPTI.
4. Use the following credentials to login to EMPTI's Postgresql database to access data.
```
Host: localhost
Port: 5433
Database: empti
User: root
Password: password
```
