This page describes how to set up EMPTI for development.
# Requirements
The following programs must be installed in order to start developing with EMPTI.
* [NPM](https://www.npmjs.com/)
* [Node.js](https://nodejs.org/en/)
* [Express](https://expressjs.com/)
* [PostgreSQL](https://www.postgresql.org/)
* Optional: [pgAdmin](https://www.pgadmin.org/)

# Setup
1. Start a PostgreSQL instance at `localhost:5432`
2. Create a database called `empti`
3. Clone this repo: `git@github.com:austinmacmath/EMPTI.git`
4. Change directories: `cd EMPTI`
5. Restore the database dump: `psql empti < synergy_dump.sql`

# Launching the application
1. Start the application: `DEBUG=empti:* npm start`
2. Navigate to [localhost:3000](http://localhost3000)