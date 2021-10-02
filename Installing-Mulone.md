# Installing Mulone on your device

 ### **STEP 1.** Install git on your local system

FOR WINDOWS:
<a href="https://git-scm.com/download/win">Git for Windows</a>

FOR LINUX:

```bash
$ yum install git -y
```
OR
```bash
$ sudo apt-get install git-all
```
You can refer to this for further help: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git


### **STEP 2.** Clone this repository in your local system
```bash
$ git clone https://github.com/simranquirky/MULONE.git
```
### **STEP 3.** Installing Apache server
```bash
$ sudo apt update
$ sudo apt install apache2
```
You can install the same using the yum command.
```bash
$ yum install httpd -y
```
### STEP 4: Install python 
```bash
$ yum install python -y
```

### STEP 5: Moving files to /var/www/html
```bash
$  mv <list_of_all_frontend_files_here> /var/www/html
```
### STEP 6: Moving files to /var/www/cgi-bin
```bash
$ mv /Backend/* /var/www/cgi-bin

```

### STEP 7: Update the URLs in the frontend files
the URLs of the respective backend files need to be updated in the frontend file

### STEP 9: Start the server
```bash
$ systemctl start httpd
$ systemctl status httpd

```
The status command confirms the successful start of our server
