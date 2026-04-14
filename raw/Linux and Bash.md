[[IBM backend]]

## intro to Linux
1. [LTS]: Long-term support
2. [Kernel]: Core OS component responsible for managing memory, processing and security. kernel interacts with hardware level
3. ![[Pasted image 20260211125722.png]]
 4. use Yum to install  RPM  package,
 5. use APT to install deb based packages.
 6. porque estas es la  mejor manera que
##### File Systems
1. begins at [/]: root dir
	1. [/bin]: binaries to run programs
	2. [/usr]: user programs
	3. [/home]: all personal files
	4. [/boot]: bootfiles for startup
	5.  [/media]: temporary connected media like cd or USB files
2. [~]: home dir
3. [.]: current dir
4. [..]: parent dir

### Shell Bash
[[comands]]

### Shell Scripting
1. [shebang #! /bin/bash]
2. Pipe command |
	1. [ls | sort  -r] <- means pipe the output of the ls command to sort in -r (Reverse order)
3. set <- checking the environmental variable
4. setting a variable ["GREETINS="Hello"]  " <-No spaces
	1. to check that specific variable we can do echo $GREETINGS
5. [unset GREETING ]<-unsets the variable
6. :slash: use as a scape char in case of spcial char usage in strings
7. [export] makes the variable and environmental variable
	1. ej: [env | grep "GREE"] <- pipes the lines from env to grep, grep shows the information matching GREE
8. ![[Pasted image 20260211172328.png]]
9. > redirect to file, >> append to file, 2> redirect stderror, 2>> append stderror, < redirect file contents to stdin
10. store output of command to var --> [here = $(pwd)]
11. [ls file_2021-06-??.json]
12. batch mode: commnad; commnad
13. Concurrent mode: commnad & commnad
14. ![[Pasted image 20260211174805.png]]
15. ![[Pasted image 20260211175020.png]]
	1. check for the number of command-line arguments $# read by some bash script
	2. use [] inside [] for integer comparison
16. if can use && and || for comparisons between different conditions
17. using notation[ $((op))] to evaluate arithmetic opperations
18. [Array]: to declare array we use [my_array=(1 2 "three" "four" 5)]
	1. or declare -a empty_array
	2. add items to array: [my_array +=("six")]
	3. array indexing = [echo $(my_array[0])]
19. looping:
	1. ```bash
		for item in ${my_array[@]}; do
			echo $item
		done
	   ```
	   or:
	   ```bash
	   for i in ${!my_array[@]}; do
		  echo ${my_array[$i]}
		done
	   ```
	   also
	```bash
	N=6
	for (( i=0; i<=$N; i++ )) ; do
		echo $i
	done
	```
	

## example bash script to populate array from csv
```bash
#!/bin/bash

csv="./arrays_table.csv"

rm ./col_3.txt

rm ./report.csv

  

arr1=($(cut -d "," -f 1 $csv))

arr2=($(cut -d "," -f 2 $csv))

arr3=($(cut -d "," -f 3 $csv))

  

n=$(cat $csv | wc -l)

col_3=("column_3")

  

for (( i=1; i<$n; i++)); do

   col_3[$i]=$((arr2[$i] - arr1[$i]))

  

done

  

for ((i=0; i<$n; i++)); do

    echo "${col_3[$i]}" >> "col_3.txt"

done

  

touch report.csv

paste -d "," $csv col_3.txt > report.csv
```

bash range 
```bash
for i in {0..5}; do
    echo "this is iteration number $i"
done
```



1. theia@theia-kevinplaythi:/home/project$ ls -l backup.sh 
-rwxr--r-- 1 theia users 1433 Feb 12 12:08 backup.sh

2. theia@theia-kevinplaythi:/home/project$ ls  -l
total 24
-rw-r--r-- 1 theia users 4421 Feb 12 12:15 'backup-[1770916520].tar.gz'
-rwxr--r-- 1 theia users 1433 Feb 12 12:08  backup.sh
drwxr-sr-x 2 theia users 4096 Feb 12 12:15  important-documents
-rw-r--r-- 1 theia users 4995 Sep 28  2022  important-documents.zip

3. theia@theia-kevinplaythi:/home/project$ sudo cp backup.sh /usr/local/bin/
theia@theia-kevinplaythi:/home/project$ ls -l /usr/local/bin/*.sh
-rwxr--r-- 1 root root 1433 Feb 12 12:18 /usr/local/bin/backup.sh
-rwxr-xr-x 1 root root 1268 Nov  3 17:02 /usr/local/bin/cleanup.sh
-rwxr-xr-x 1 root root 1490 Nov  3 17:02 /usr/local/bin/entrypoint-basic.sh
-rwxr-xr-x 1 root root 2515 Nov  3 17:02 /usr/local/bin/entrypoint.sh
-rwxr-xr-x 1 root root  503 Nov  3 17:02 /usr/local/bin/install_kubens.sh
theia@theia-kevinplaythi:/home/project$ 

4. theia@theia-kevinplaythi:/home/project$ crontab -l
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command
0 0 * * * /usr/local/bin/backup.sh /home/project/important-documents /home/project
theia@theia-kevinplaythi:/home/project$ 