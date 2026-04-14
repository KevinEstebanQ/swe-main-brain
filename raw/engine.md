[[SQLAlchemy]]
1. In SQLAlchemy, the **engine** is the object that represents your **database connection configuration**.
2. This object knows:

✔ what database to talk to (SQLite, Postgres, MySQL, etc)  
✔ how to connect to it (URL, credentials, ports)  
✔ how to execute SQL statements  
✔ how to manage connection pooling, threading, etc.

Base.metadata.create_all(bind=engine)
1. “Bind (attach) this metadata to that engine so SQLAlchemy knows _where_ to create the tables.”