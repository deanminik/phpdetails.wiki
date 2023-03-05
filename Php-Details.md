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

![image](https://user-images.githubusercontent.com/43184649/222945897-40eca213-3d1e-4c33-92e3-9d7a0bc1ecf4.png)




