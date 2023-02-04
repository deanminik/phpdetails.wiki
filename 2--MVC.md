## Details
The recommendation is a directory of the project inside 3 directories with model, view, and controller

For more details use the manual PHP and MySQL located in drive, also see the commit [CRUD and MVC] in the directory MVC which also is implementing R from CRUD functions

To run the program add the controllers to the index, and activate the server from the index.php not from the internal pages like model, views etc. 

### Steps
1-Create a folder with the name of the project.
2-Create an index.php
3-Create 3 directories: views, models, and controllers
4-You can start with whatever you want, but this is my recommendation:
5-database connection. Inside model, create config file with the **define** variables to implement in the class of Database
6-Create the first model related to the properties of any entity from your database. For example model_persons.php
see this structure.
 
https://github.com/deanminik/phpdetails/commit/86528fa7ccbdceb7a9926d09d9aeec50d74d30e7#diff-f33e41115488ac7eef173f5b44c477e78bb58a51e884f5877d3c0eeb374a533e



## Errors detected from the server

**_Closed without sending a request; it was probably just an unused speculative preconnection_**

Do not worry about it, is the connection with the CDN in bootstrap, you can confirm just by commenting on that line inside the header 

https://forum.laravel-livewire.com/t/artisan-serve-closed-without-sending-a-request/2419
_That “not sent request” was possibly caused by a bootstrap dropdown (or it’s modification) and the whole issue was a typo… in “wire:click”._
_:slight_smile: Sorry for bothering you with that._