## Foreach 
Is your best friend to read all objects created in an array 

```
<?php foreach ($myarray as $object) : ?>
    //your html code
<?php endforeach; ?>
```

## POO Database 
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
            die('Connection failed:  ' . $e->getMessage() . "The line with the error is : " . $e->getLine());
        }
    }
}

```

## Connection.php

```
<?php
include("./database.php");

$database = new Database("127.0.0.1:3406", "dev", "secret", "testingPhp");
$conn = $database->connect();
```

## view.php with Read and Insert 

```
<body>
    <?php
    include("./connection.php");

    $stmt = $conn->query("SELECT * FROM user_data"); //resultset

    //Now we need to store our result set in an object array 

    $registers = $stmt->fetchAll(PDO::FETCH_OBJ); //Our objects Array

    if (isset($_POST["inputInsert"])) {
        //if you have pushed the input with the name inputInsert, then do this ->
        $name = $_POST["inputName"];
        $lastname = $_POST["inputLastname"];
        $address = $_POST["inputAddress"];

        $sql = "INSERT INTO user_data (ud_name, ud_lastname, ud_address) VALUES (:name, :lastname, :address)";
        $result = $conn->prepare($sql);
        $result->execute(array(":name" => $name, ":lastname" => $lastname, ":address" => $address));
        header("Location:index.php");
    }

    ?>
    <div class="container">
        <div class="row justify-content-center align-items-center g-2">
            <form action="<?php echo $_SERVER['PHP_SELF'] ?>" method="post">
                <table class="table">
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Name</th>
                            <th>Last Name</th>
                            <th>Address</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody>

                        <?php foreach ($registers as $person) : ?>

                            <tr>
                                <td><?php echo $person->id ?></td>
                                <td><?php echo $person->ud_name ?></td>
                                <td><?php echo $person->ud_lastname ?></td>
                                <td><?php echo $person->ud_address ?></td>

                                <td>
                                    <a href="delete.php?id=<?php echo $person->id ?>" type="button" class="btn btn-danger">Delete</a>
                                    <a href="edit.php?id=<?php echo $person->id ?>& name=<?php echo $person->ud_name ?> & lastname=<?php echo $person->ud_lastname ?> & address=<?php echo $person->ud_address ?>"><input class="btn btn-warning" type="button" name="inputUpdate" value="Update"></a>
                                </td>
                            </tr>
                        <?php endforeach; ?>
                        <tr>
                            <td></td>
                            <td><input type="text" name="inputName"></input></td>
                            <td><input type="text" name="inputLastname"></input></td>
                            <td><input type="text" name="inputAddress"></input></td>
                            <td>
                                <button type="submit" class="btn btn-success" name="inputInsert">Insert</button>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </form>
        </div>
    </div>

</body>
```
![gif_name](https://drive.google.com/uc?export=view&id=1yvTMNMWxRfGdGP4j8kVxqiIOKNsD1cdh)
## Delete.php
```
<?php

include ("./connection.php");

$id=$_GET["id"]; //The id came from the parameter(?) of a <a> btn delete 

$conn->query("DELETE FROM user_data WHERE id='$id'");

header("location:index.php");
```

## Update.php 
```
<body>
    <?php
    include("./connection.php");
    if (!isset($_POST["inputUpdate"])) {
        //came from another form (external)
        $id = $_GET["id"];
        $name = $_GET["name"];
        $lastname = $_GET["lastname"];
        $address = $_GET["address"];
    } else {
        //came from php_self form 
        $id = $_POST['id'];
        $name = $_POST["name"];
        $lastname = $_POST["lastname"];
        $address = $_POST["address"];

        $sql = "UPDATE user_data SET ud_name=:theName, ud_lastname=:theLastName, ud_address=:theAddress WHERE id =:theId";
        $result = $conn->prepare($sql);
        $result->execute(array(":theId" => $id, ":theName" => $name,  ":theLastName" => $lastname, ":theAddress" => $address));

        header("Location:index.php");
    }


    ?>
    <div class="container">
        <div class="row justify-content-center align-items-center g-2">
            <form method="post" action="<?php echo $_SERVER['PHP_SELF'] ?>">
                <table class="table">
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Name</th>
                            <th>Last Name</th>
                            <th>Address</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><input type="hidden" name="id" value="<?php echo $id ?>"></td>
                            <td><input type="text" name="name" value="<?php echo $name ?>"></td>
                            <td><input type="text" name="lastname" value="<?php echo $lastname ?>"></td>
                            <td><input type="text" name="address" value="<?php echo $address ?>"></td>
                            <td>
                                <input class="btn btn-warning" type="submit" name="inputUpdate" value="Update">
                            </td>
                        </tr>
                    </tbody>
                </table>
            </form>
        </div>
    </div>
</body>
```
![gif_update](https://drive.google.com/uc?export=view&id=1ouhsxVkudHJ5aWWcoga0BxDhl905Fy3E)