[[DevSecOps]]

* Attack that passes a string as input to exploit a database
## Types
* SQL manipulation
	* Editing a raw SQL Where clause or union statement to always return true, ex: add or 'a' = 'a' to the input to manipulate the SQL statement
* Code Injection
	* manipulate the string to add a new statement entirely or comment out the following lines of the statement like the following injection: "; DROP TABLE Users; --" we start with a  ";", that means a new statement, then end the injection with "--", meaning that the rest of the concatenated statement will be commented out, meaning unreachable, so the function now evaluates as a dropped table, bye bye users database
* Function call injection
	* inserts custom function like the following : ![[Pasted image 20260401123738.png]]
* Buffer overflow
	* allocates more data in a buffer that it can store, causses a crash or code execution. 
	* exploitable functions are tz_offset, to_timestamp_tz, bfilename
* 