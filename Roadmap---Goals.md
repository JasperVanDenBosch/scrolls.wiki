Filtering
=========

#### Units

* interface to browse filters, i.e. a list of links to Apps
* Query object
* Query factory
* requires aggregated data from Stats to determine list of values for query, e.g. all apps.


Error notification
==================

#### Units

* interface to setup Notification filter
* Nginx message with http code attribute
* Notification persistence
* serializable query as filter
* on receiving a message, check filter
* send notification (`requests` call to webhook configured in conf file)
* link to detailed message view

Traffic stats
=============

#### Units

* Stats persistence
* Stats processor / Aggregator
* Stats interface
* wishlist:
    * total number of messages collected (vs stored)
    * list of unique apps, hosts,

Performance monitoring
======================

* https://www.nginx.com/blog/using-nginx-logging-for-application-performance-monitoring/

