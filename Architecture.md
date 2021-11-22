This page describes the architecture of EMPTI. 

This section is meant to describe the technical details of how EMPTI is designed. It should help researchers understand how the system works and how to modify it.

EMPTI is a web application built with the [Express](https://expressjs.com/) framework. [Jade](https://jade-lang.com/) is used as the template engine and [PostgreSQL](https://www.postgresql.org/) is used for data storage. 

![Architecture Diagram](https://github.com/austinmacmath/EMPTI/blob/master/empti_architecture.png)

# Frontend
The frontend consists of Jade template files, their corresponding JavaScript files, and their corresponding stylesheets. 

The code and for [Predictionary](https://github.com/asterics/predictionary), the word prediction library used in EMPTI, lives in the frontend as well and can be found in [email.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/email.js), [jquery-3.4.1.min.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/jquery-3.4.1.min.js), and [lz-string.min.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/lz-string.min.js). This code lives in the frontend rather than the backend to avoid client requests to the server every time a word needs to be processed by Predictionary. 

## Directories
* [views](https://github.com/austinmacmath/EMPTI/tree/master/views): Contains all `.jade` files used to render HTML.
* [public/javascripts](https://github.com/austinmacmath/EMPTI/tree/master/public/javascripts): Contains client-side `.js` files. Each JavaScript file corresponds to a `.jade` file of the same name.
* [public/stylesheets](https://github.com/austinmacmath/EMPTI/tree/master/public/stylesheets): Contains all `.css` files. Each CSS file corresponds to multiple `.jade` files of similar name.
* [public/images](https://github.com/austinmacmath/EMPTI/tree/master/public/images): Contains any images used in EMPTI.
* [public/dictionaries](https://github.com/austinmacmath/EMPTI/tree/master/public/dictionaries): Contains text corpora used to train Predictionary.

# Backend
The backend consists of router code located in the server and a database. 
## Directories
* [routes/index.js](https://github.com/austinmacmath/EMPTI/blob/master/routes/index.js): Routes for GET and POST requests for EMPTI.
## Database
* [synergy_dump.sql](https://github.com/austinmacmath/EMPTI/blob/master/synergy_dump.sql): SQL for database table creation and default email prompt insertion.
### Tables
* dprime: 
* email_prompts:
* manipulation_check_1:
* manipulation_check_2: 
* participants:
* questionnaire_1:
* questionnaire_2:
* questionnaire_3:
* questionnaire_4:
* questionnaire_5:
* questionnaire_6:
* responses:
* survey_1:
* survey_2:
* survey_3:
* survey_4:
* survey_5:
* survey_6:
* survey_gen_1:
* survey_gen_2:
* survey_gen_3:
* survey_gen_4:
* survey_gen_5:
* survey_gen_6:
* survey_gen_7: