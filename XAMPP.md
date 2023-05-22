Go to XAMPP and download the file xampp-linux-x64-8.2.0-0-installer.run the version obviously could be different 

https://www.apachefriends.org/

**Make the file executable:**
```
chmod +x xampp-linux-x64-8.2.0-0-installer.run
```
**Start installation** 

```
./xampp-linux-x64-8.2.0-0-installer.run
```
Follow the on-screen instructions to complete the installation process.
Once the installation is complete, you can start XAMPP by running the following command:

## Run or Start 
```
sudo /opt/lampp/lampp start
```
Those details are only for terminals like this 

![Screenshot_2023-02-05_15-07-17](https://user-images.githubusercontent.com/43184649/216845853-a52bb51d-c83c-4d7e-a191-384c4ef41a4f.png)

To verify that XAMPP is running correctly, open a web browser and navigate to **http://localhost.** You should see the XAMPP start page.

![Screenshot_2023-02-05_15-17-44](https://user-images.githubusercontent.com/43184649/216846431-680bc230-d79e-429d-8b14-21c5adb51372.png)

To close you can **stop** with this command:

```
sudo /opt/lampp/lampp stop
```
![Screenshot_2023-02-05_15-20-15](https://user-images.githubusercontent.com/43184649/216846510-bc1f0a29-cb55-4c68-911d-721c1e11fac3.png)

______________________________________________________

## Searching xampp after installation
Go to the root /opt/lampp

Then

## Run xampp

```
sudo ./manager-linux-x64.run
```
When xampp is running go to the tab Manage Server

To run all services, click on Start all 

##Apache Web Server in not running 

If some option is not working like msql, change the port

If apache web server does not run

Open the terminal and add this

```
sudo netstat -nap | grep :80
```

you will see something like tcp6 0 0 :::80 :::* LISTEN 1078/apache2

then run sudo kill 1078 - in my case 1078 (in your case probably another number) 

```
sudo kill 1078
```
Then you can add port 80 correctly by running the start button

## Create a project

Inside the /opt/lampp/name of your new project folder 
add a php file like index.php

Now open your browser and add this http://localhost/name of your folder project
Like this http://localhost/app