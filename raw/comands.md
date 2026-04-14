[[Linux and Bash]]
1. [uname]: OS name
	1. -s -r displays the name and the version
	2. -v displays  more information
2. [ps]: running processes
	1. -e list all process running
3. [top]: resource usage
	1. table of prorcesss
	2. -n 3 top 3 running tasks
4. [df]: mounted file system
	1. -h makes human readable
	2. -h ~ human readable disk usage information on the home drive
5. [date]: today's date "+%....."
	1. using -r and a file will display the last time the file was modified
		|`%d`|Displays the day of the month (01 to 31)|
		|`%h`|Displays the abbreviated month name (Jan to Dec)|
		|`%m`|Displays the month of year (01 to 12)|
		|`%Y`|Displays the four-digit year|
		|`%T`|Displays the time in 24 hour format as HH:MM:SS|
		|`%H`|Displays the hour|
	
6. [cp]: copy a file, usage is cp (source-dir) (destination-dir) 
	1.  doing -r source dest will copy all files recursively
	2. 
7. [mv]: change a files location
8. [chmod]: modify file permissions
	1. + "x|r|w|" to add permissions to a file
	2. 
		|`r`, `w`, `x`|**Permissions**: read, write, and execute|
		|`u`,`g`, `o`|**User categories**: user, group, and all others|
		|`+`, `-`|**Operations**: grant and revoke|
9. [wc]: get count of lines, words, characters in a file
	1. -l
10. [grep]: lines matching a pattern
	1. using pattern like ch returns every line containing said pattern, doing the -i option makes the search case insensitive
	2. 
		|`-n`|Along with the matching lines, also print the line numbers|
		|`-c`|Get the count of matching lines|
		|`-i`|Ignore the case of the text while matching|
		|`-v`|Print all lines which do not contain the pattern|
		|`-w`|Match only if the pattern matches whole words|
		
11. [find]: find files matching a pattern
	1. find . -name "a.text" will find a file with that name, doing -iname would make it case sensitive
12. [rmdir]: remove directory
13. [cut]: from start-stop (filename) cuts and prints the cut words from the letter at 2 from letter at 9
	1. doing a -d ' ' would specify fields separated by a space, doing -f2 would return the second field created by this separation 
14. [paste]: concatenates all given files and prints the output, doing option -d ',' would creeate a comma delimeter
15. [tar]: archive a set of files
	1. using -cf flags tells to create a new archive and read information from file instead of stdin
	2. adding the z flag will also Compress the File
		1. Usage : tar -czf notes.tar.gz notes
	3. doing -xf will extract all files
	4. to extract and decompress we do -xzf
	5. 1. 0 3 * * 1 tar -cvf my_backup_path\my_archive.tar.gz $HOME\
16. [zip]: compress a set of files
	1. doing -r permits compression at rs 
17. [unzip]: extract files from a compressed zip archive
18. [hostname]: prints the host name
	1. do  -i to view the ip addresses of the host
19. [ping]: send packets to the URL and print response
20. [ifconfig]: display  configure system network interfaces
21. [curl]: display content of file at URL
	1. doing -o would pipe the output to a given file
22. [wget]: download file from URL
23. [ip]:used to configure or display network interface parameters for a network
	1. Using the a with no dash displays all network interface information
	2. doing ip addr show eth0 displayd thr configuration of a particular device called eth0
24. [ls]:
	1. 
		|`-a`|list all files, including hidden files|
		|`-d`|list directories only, do not include files|
		|`-h`|with `-l` and `-s`, print sizes like 1K, 234M, 2G|
		|`-l`|include attributes like permissions, owner, size, and last-modified date|
		|`-S`|sort by file size, largest first|
		|`-t`|sort by last-modified date, newest first|
		|`-r`|reverse the sort order|

25. [crontab -e]: opens editor for cronological tasks
	1. -l list of all cron jobs
	2. Job syntax is : m h dom mon dow command
		1. they stand for minute, hour, day of month, month, day of week
		2. example 30 15 * * date >> sundays.txt (append current day every sunday and 3:30)