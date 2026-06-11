## 1.) Run a command to display your current working directory path ?
 [pwd] is known as PRESENT WORKING DIRECTORY
```
pwd
```
## 2.) Move to/etc and verify your location ?
```
cd /etc
pwd
```
## 3.) Change your Directory from /etc to/usr/bin and confirm using pwd ?
```
cd /usr/bin
pwd
```
## 4.) Move one level up from your current directory ?
```
cd..
```
## 5.) Return to your home directory from anywhere in the filesystem using a single command ?
```
cd
```
## 6.) List all files and directories (including hidden ones) in your home directory ?
```
ls -a /home/sanjeev
```
## 7.) Display files in long format, showing file permissions, size, and date ?
```
ls -l
```
## 8.) List all files in /var/log sorted by modification time, with the newest first ?
```
ls -t /var/log
```
## 9.) Create a directory named backup_files inside home directory ?
```
mkdir /home/sanjeev/backup_files
```
## 10.) Create a nested directory structure home directory/projects/java/src in a single command ?
```
mkdir -p /home/sanjeev/projects/java/src
```
## 11.) Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory ?
```
touch log1.txt log2.txt log3.txt
```
## 12.) Update the modification timestamp of log1.txt without changing its contents ?
```
touch log1.txt
```
## 13.) Display the content of the file /etc/oratab on the terminal ?
```
cat /etc/oratab
```
## 14.) Combine the content of part1.txt and part2.txt into a new file named final.txt ?
```
cat part1.txt part2.txt > final.txt
```
## 15.) Count the number of lines, words, and characters in a file named /var/log ?
```
wc /var/log
```
## 16.) Display only the number of lines in /etc/services ?
```
wc -l /etc/services
```
## 17.) Find all lines containing the word “error” inside /var/log ?
```
grep error /var/log
```
## 18.) Search recursively for the keyword “error” inside /var/log ?
```
grep -R error /var/log
```
## 19.) Count how many times the word “failed” appears in auth.log ?
```
grep failed auth.log | wc -l
```
## 20.) Copy a file named part1.txt from home location to /backup / ?
```
cp /home/sanjeev/part1.txt  /backup/
```
## 21.) Copy an entire directory /scripts (including its contents) to /backup/scripts/ ?
```
cp -r /scripts /backup/scripts/
```
## 22.) Rename the file part1.txt to data_old.txt ?
```
mv part1.txt data_old.txt
```
## 23.) Move all .txt files from home directory to home directory/backup ?
```
mv /home/sanjeev/*.txt /home/sanjeev/backup/
```
## 24.) Display the full calendar for the year 2026 ?
```
cal 2026
```
## 25.) Show the calendar for the current month along with the previous and next month ?
```
cal -3
```

# THANKYOU!
