[[DataBases]]
usual models being used for storing data are 
### Key-Value stores
1. can be simple ints or strs to complex JSON docs, examples are: REDIS, MEMCACHED, DYNAMODB
### Document Based 
---store each record and data withing a single doc, they have flexible indexing, analytics over collections of docs, preffered for eCommerce platforms, medical records and CRM platforms 
1. ----- not good for complex search queries or multi operation transactions. examples are MongoDB, documentDB, couchDB and cloudant
### Column Based
--- data is stored in cells grouped as columns of data instead of rows
1. logical groupings are called column families
	1. all cells corresping to a columns are saved as a continuous disk entry
	2. great for systems taht require heavy writes requests, storing time-series data, weather data and IoT data 
	3. -------Not good for complex queries
	4. examples are Cassandra and HBASE
### Graph-based
--- data bases are great for graphical models to represent and store data, great for visualizing and analyzing connections between different pieces of data
1. social networks, product reccommendations, network diagrams, Fraud detection,
	1. ----not good for high volume transactions 
	2. examples are Neo4j and CosmosDB

## MongoDB
[[MongoDB]]
