# Synopsis

This article is designed to address potential concerns over scaling and how to best prepare for it

# Details

## Some caveats

A lot of this concern and how we'd address it when making the product will revolve around the hardware being used for the project.  If this product was being hosted in a cloud environment, there are good tools for automatically scaling applications based on number of instances (horizontal scaling) or individual instance speciciations (vertical scaling).

## Potential developer solutions

As for specific problems that developers could handle, I'd recommend the following:
* Database optimization
    * we could use various table types (like MyISAM in MySql) if we're only expecting selects on certain tables
    * we could use specific indexes and take advantage of them in queries for tables
    * we could use views to simplify some tables and joins to make access faster
    * we could use EXPLAIN on queries to see how they're using indexes and either improve the queries or the indexes themselves
    * we could offload some volatile data to a caching service (like Redis) to handle there
* Code optimization
    * I don't think that we should be concerned with code optimization on a first pass - you can go crazy trying to handle code optimization while trying to create an MVP for a project
    * If we need to, we can make sure to minimize the use of loops and data access in the project to keep things smooth, but not at the loss of maintainability