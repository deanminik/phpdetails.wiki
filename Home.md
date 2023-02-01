# Php Details

## Form + login + msql PDO + POO

form.php
```
      <form action="login.php" method="post">

            <div class="mb-3 row">
                <div>
                    <h1>Welcome to the login</h1>
                </div>
                <label for="inputName" class="col-2 col-form-label">Name</label>
                <div class="col-4">
                    <input type="text" class="form-control" name="inputName" id="inputUsername" placeholder="">
                </div>
            </div>
            <div class="mb-3 row">
                <label for="inputPassword" class="col-2 col-form-label">Password</label>
                <div class="col-4">
                    <input type="password" class="form-control" name="inputPassword" id="inputPassword" placeholder="">
                </div>
            </div>

            <div class="mb-3 row">
                <div class="offset-sm-2 col-sm-4">
                    <button type="submit" class="btn btn-primary">Action</button>
                </div>
            </div>
        </form>

```