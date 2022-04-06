Welcome to the phpdetails wiki!

### Install xampp
some-app is an example of the name

Open a terminal
enter
```
 cd /home/user/Downloads or the directory you need
```
enter
```
chmod +x some-app.run
```

```
enter ./some-app.run
```

if step 4 fails with a message including 'permission denied', try entering sudo ./some-app.run (you will need to enter your password for this).

When the application runs, click on open application folder

work in htdoc and create folders for every site you need

### runnig xamp in manage server 
if some option is not working like msql, change the port 

if apache web server does not run 

open the terminal end add this 

"
If when starting Apache server XAMPP responds "Another web server is already running", run this command: sudo netstat -nap | grep :80
"
```
sudo netstat -nap | grep :80
```

you will see something like tcp6       0      0 :::80         :::*  LISTEN      1078/apache2

then run sudo kill 1078 - in my case 1078 (in your case probably another number)

then you can add port 80 correctly 

Now open your brower and add this http://localhost/website or name of your project/

### Work with a editor

To work with the xamp file we need to give permission to create files 
so open your terminal en add

```
pwd
```
to see the path, then add the command with the path from the pwd result 
```
sudo chmod -R 777 /path/to/directory
```