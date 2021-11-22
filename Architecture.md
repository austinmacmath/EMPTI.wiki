This page describes the architecture of EMPTI. 

This section is meant to describe the technical details of how EMPTI is designed. It should help researchers understand how the system works and how to modify it.

EMPTI is a web application built with the [Express](https://expressjs.com/) framework. [Jade](https://jade-lang.com/) is used as the template engine and [PostgreSQL](https://www.postgresql.org/) is used for data storage. 

# Frontend
### Directories
* [views](https://github.com/austinmacmath/EMPTI/tree/master/views): Contains all `.jade` files used to render HTML.
* [public/javascripts](https://github.com/austinmacmath/EMPTI/tree/master/public/javascripts): Contains client-side `.js` files. Each JavaScript file corresponds to a `.jade` file of the same name.
# Backend