[[Aprendizaje de tecnologias]]
 database toolkit and **Object-Relational Mapper (ORM)** that provides a flexible, high-performance interface for interacting with relational databases

1. ![[Pasted image 20260120122216.png]]
	1. declarativeBase is the parent class for all your mapped models. When you define a class that inherits from this base and includes a `__tablename__` attribute, SQLAlchemy automatically generates the necessary `Table` and `mapper()` objects internally.
2. Session:
	1. ![[Pasted image 20260120122607.png]]
		1. create_[[engine]] creates a connection engine to the database
		2. sessionMaker creates sessions which talk to the DB
3. ![[Pasted image 20260120123006.png]]
	1. URL tells the SQLAlchemy where the DB is, echo prints all sql statements to the console, future  is to use the 2.0 style engine behaviour, connect_args = check same thread False allows the use of the connection accross multiple threads, non sqlite DB do not need the connect args flag
4. ![[Pasted image 20260120123344.png]]
		1. session maker creates a factory class for new session objects
			1. db=SessionLocal()
			2. bind connects the created session to said engine
			3. we control when to Flush/commit
5. ![[Pasted image 20260120124053.png]]
	1. User is a programmer made class that inherits from the BaseModel to track the model, generate table metadata and map class attributes to DB colums,
	2. teach attributes is a Column `Primary_Key` marks the attribute as the primary, `index` creates a DB index for faster lookups like queries by id, `nullable` requires filed, `unique` enforces unique values, `default` gives a default value to the attribute
6. ![[Pasted image 20260120131744.png]]
	1. Base holds the metadata about all models that inherit from it, engine represent the connection to the database, User makes python execute the class definition
	2. Base.metadata.create_all(bind_engine) looks at every model registered with Base.metadata and create any missing tables iin the database specified by engine