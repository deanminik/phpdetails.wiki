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

