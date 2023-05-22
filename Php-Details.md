## Foreach 
Is your best friend to read all objects created in an array 

For more details, see the commit [CRUD and MVC] CRUD directory 

```
<?php foreach ($myarray as $object) : ?>
    //your html code
<?php endforeach; ?>
```

## SQL injection prevent malicious code

### htmlentities 

is a PHP function that converts all applicable characters to their corresponding HTML entities. This is useful for displaying text on a web page and prevents malicious code injection, as it encodes characters like < and > into their HTML entity form < and > respectively, which are not executed by the browser as HTML.

```
$str = "<p>Hello World!</p>";
echo htmlentities($str);
```
output
&lt;p&gt;Hello World!&lt;/p&gt;

### addslashes 
Is a PHP function that returns a string with backslashes added before characters that need to be escaped. Backslashes are added before the following characters: \x00, \n, \r, , ', " and \x1a. This is useful when working with strings that will be used in a database query, as it helps to prevent SQL injection attacks.

```
$str = "I'm learning PHP";
echo addslashes($str);
```
output
I\'m learning PHP

## Upload images
To upload images with specifications is important to add nested conditionals for every variable like this example:

See more details in this commit: https://github.com/deanminik/phpdetails/commit/bebeb33f823c80bc00b0d531a62683d16e8a224f 

```
$image_name = $_FILES['inputImage']['name'];

$type_image = $_FILES['inputImage']['type'];

$size_image = $_FILES['inputImage']['size'];
$sizeInKb = floor($size_image / 1024);

echo $sizeInKb . ' KB <br>';
echo $type_image . ' <br>';

if ($type_image == 'image/jpeg' || $type_image || 'image/png') {
    if ($sizeInKb < 1024) {
        if ($type_image != 'image/gif') {
            //Place to store the image
            $directory_destination = $_SERVER['DOCUMENT_ROOT'] . '/UPLOAD_IMAGES/images/';

            //Moving the image from the temporal directory to the directory selected
            move_uploaded_file($_FILES['inputImage']['tmp_name'], $directory_destination . $image_name);
            echo 'The image is in the correct format and size';
        } else {
            echo "The image must be in format JPG or PNG";
        }
    } else {
        echo "The image must be less than 1MB";
    }
} else {
    exit("The image must be in format JPG, PNG or GIF the app stopped, reload");
}
```
 
## Form + login + msql PDO + POO

**form.php**
```
<form action="login.php" method="post">

   <input type="text" name="inputName">

   <input type="password" name="inputPassword">

   <button type="submit">Action</button>

</form>

```

**Login.php**

![gif_name](https://drive.google.com/uc?export=view&id=1MhSI5uUlWa8U9wTBy_EVPDsmRRpp2vEt)

```
<?php

class Database
{
    private $servername;
    private $username;
    private $password;
    private $dbname;
    private $conn;

    public function __construct($servername, $username, $password, $dbname)
    {
        $this->servername = $servername;
        $this->username = $username;
        $this->password = $password;
        $this->dbname = $dbname;
    }

    public function connect()
    {
        try {
            $this->conn = new PDO("mysql:host=$this->servername;dbname=$this->dbname", $this->username, $this->password);
            $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
            return $this->conn;
        } catch (PDOException $e) {
            die('Connection failed:  ' . $e->getMessage());
        }
    }
}

$username = $_POST['inputName'];
$password = $_POST['inputPassword'];

$database = new Database("127.0.0.1:3406", "dev", "secret", "testingPhp");
$conn = $database->connect();

// $stmt the meaning = statement
$stmt = $conn->prepare("SELECT * FROM users WHERE user_name=:username AND user_password=:password");
$stmt->bindParam(':username', $username);
$stmt->bindParam(':password', $password);
$stmt->execute();

if ($stmt->rowCount() > 0) {
    echo "Welcome, " . $username;
} else {
    echo "Wrong username or password";
}

$conn = null;
```

### Inserts
To insert it into the database, just replace this line of code:
```
$stmt = $conn->prepare("SELECT * FROM users WHERE user_name=:username AND user_password=:password");
```
for this one 
```
$stmt = $conn->prepare("INSERT INTO users (user_name, user_password) VALUES (:username, :password)");
```


## Encryption of password

Just add this new line after the password variable of the previous code
From the database interface this will be encrypted. 

```
$encrypted_password = password_hash($password, PASSWORD_DEFAULT);
```

You can change the cost by adding a parameter, with an array at the end like this:

```
$encrypted_password = password_hash($password, PASSWORD_DEFAULT, array("cost"=>12));
```

### Login with encrypted passwords 

```
<?php

class Database
{
    private $servername;
    private $username;
    private $password;
    private $dbname;
    private $conn;

    public function __construct($servername, $username, $password, $dbname)
    {
        $this->servername = $servername;
        $this->username = $username;
        $this->password = $password;
        $this->dbname = $dbname;
    }

    public function connect()
    {
        try {
            $this->conn = new PDO("mysql:host=$this->servername;dbname=$this->dbname", $this->username, $this->password);
            $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
            return $this->conn;
        } catch (PDOException $e) {
            die('Connection failed:  ' . $e->getMessage());
        }
    }
}

$username = htmlentities(addslashes($_POST['inputName']));
$password = htmlentities(addslashes($_POST['inputPassword']));

$database = new Database("127.0.0.1:3406", "dev", "secret", "testingPhp");
$conn = $database->connect();

$stmt = $conn->prepare("SELECT * FROM users WHERE user_name= :username");
$stmt->bindParam(':username', $username);

$stmt->execute();

while ($register = $stmt->fetch(PDO::FETCH_ASSOC)) {

    if (password_verify($password, $register['user_password'])) {

        echo "Welcome, " . $username;
    } else {
        echo "Wrong username or password";
    }
}

$conn = null;

$stmt->closeCursor(); // closeCursor method is called to close the cursor and release its resources.
```
## Debug in php visual code 
![image](https://user-images.githubusercontent.com/43184649/222944164-63492833-7149-4258-83cb-63192714c03d.png)

https://xdebug.org/docs/install

Also, install it from that page 

![image](https://user-images.githubusercontent.com/43184649/222945823-dcd6a9db-a0fa-4082-bac1-61eab413c5ce.png)

Then click here to see what do we need 

![image](https://user-images.githubusercontent.com/43184649/222945945-499aab2a-3ca7-4ff7-bb0d-f115e51ef182.png)


![image](https://user-images.githubusercontent.com/43184649/222945897-40eca213-3d1e-4c33-92e3-9d7a0bc1ecf4.png)

Know we need to see the info on our project.
Add this code to index.php 

```
phpinfo();
```

save and open it in a browser, then right-click, and click the source of the page.
Then we will see something like this 

![image](https://user-images.githubusercontent.com/43184649/222946097-e2e3c4cb-b44d-420e-9755-223ede3cfbcd.png)

that's the info of the technologies that we are using  

![image](https://user-images.githubusercontent.com/43184649/222946150-528d348c-fc9a-4bd6-b345-cbc27d881cd2.png)

copy that into the wizard opened 

![image](https://user-images.githubusercontent.com/43184649/222946172-83a0f99c-0af9-474b-80ad-645523f9dcc9.png)

we will get this:

![image](https://user-images.githubusercontent.com/43184649/222946190-1e1117e6-ec6e-4d72-8354-e8621ce79a67.png)

**Try this**
```
php -v

```
if you get this in your console:

![image](https://user-images.githubusercontent.com/43184649/222947965-0d63ff03-bd78-44d9-bd91-d3872842f347.png)

The installation is completed

### How to use the debug

**click here.**

![image](https://user-images.githubusercontent.com/43184649/222948015-6e43df2f-2bc0-4d44-8aa2-0d6b7ad20ebc.png)

**Add a breakpoint **

![image](https://user-images.githubusercontent.com/43184649/222948041-5b669c83-54f1-453f-87b8-d064eccd4491.png)

**Click in the launch script **

![image](https://user-images.githubusercontent.com/43184649/222948086-d28b2a67-3d35-4e1f-bf59-2c2f38081f56.png)

**play in start debugging **

![image](https://user-images.githubusercontent.com/43184649/222948133-b52f832b-f193-4f80-9b2a-f0a66380409d.png)

![image](https://user-images.githubusercontent.com/43184649/222948356-6b3fe5b0-0eff-4bf0-822f-8ba7c3b03bab.png)


## Passing Arguments by Reference
![image](https://user-images.githubusercontent.com/43184649/234716700-65c98093-c02c-48ca-b259-456f04c85590.png)

![image](https://user-images.githubusercontent.com/43184649/234717823-b849eb55-933f-492e-aff2-1d9d108e3b44.png)

![image](https://user-images.githubusercontent.com/43184649/234717966-5d8bb346-b833-4b54-9156-fc6b0fedced3.png)

## OOP

### Inheritance 

![image](https://user-images.githubusercontent.com/43184649/234763228-a80a45a0-4ae8-458d-ba6a-afd2994c4068.png)
![image](https://user-images.githubusercontent.com/43184649/234763257-fa13eb9f-7ae2-44f8-be04-b2a0501fedd2.png)
![image](https://user-images.githubusercontent.com/43184649/234763287-b4220b68-e3ab-410e-8e07-dfdd465de227.png)
![image](https://user-images.githubusercontent.com/43184649/234763309-f4db6b0e-e7ea-4ea4-81a6-bfdb868b6f9b.png)

### abstraction 

So practically is to create a contract to use its methods in the child classes.
In the abstract class, you cannot make an instance normally, but it is possible just call directly using ::
**Also, the abstract method must be empty.** to rewrite in the child class 


![image](https://user-images.githubusercontent.com/43184649/234773860-78016449-d720-4fce-b558-265d15c3249e.png)

![image](https://user-images.githubusercontent.com/43184649/234774225-1f2ba779-f89f-4fc3-85db-ad0223d10cfd.png)

## Composer 
Get composer
https://getcomposer.org/

See the market
https://packagist.org/

Start with composer 
create a main folder of your project to keep all files
Add this command to your terminal to start with the environment. 

```
composer init
```
![image](https://user-images.githubusercontent.com/43184649/235318688-b84243db-a0aa-4ced-b5a0-e44fb1707af2.png)

If you do not need more specifications you can just press only enter on every question

![image](https://user-images.githubusercontent.com/43184649/235318720-1f12600d-15f1-416b-87cf-b68d3649b9d5.png)

Also, add this code to your index file

```
require 'vendor/autoload.php';
```
![image](https://user-images.githubusercontent.com/43184649/235319028-8b9d4dce-7705-4f1b-a294-33f26524150c.png)


The src is to create all the files of your MVC project 

### Need to add more packages after installation?

Search here https://packagist.org/ 

Like jwt.
They give you the instructions to install:

![image](https://github.com/deanminik/phpdetails/assets/43184649/7efdc833-703b-4a94-850f-ca4fb259a8a8)

So go to your terminal inside your folder like this 

![image](https://github.com/deanminik/phpdetails/assets/43184649/416faa73-8fb7-4611-b440-230282b2020e)


composer require firebase/php-jwt