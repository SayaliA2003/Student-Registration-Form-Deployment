# STUDENT REGISTRATION FORM DEPLOYMENT
This project demonstrates the deployment of a Student Registration Form on a Linux server using a LEMP stack (Nginx + PHP + MariaDB).
The application allows users to submit student details through a web form and stores the data securely in a MySQL (MariaDB) database.
The project covers server setup, web server configuration, database creation, PHP integration, and end-to-end testing.
## Architecture

![alt text](image.jpeg)
- **Client (Browser)**: Accesses the registration form
- **Nginx**: Handles HTTP requests
- **PHP**: Processes form data and interacts with the database
- **MariaDB**: Stores student registration records
## Services Used
- Linux Server (EC2) : Hosting the application
- Nginx : Web server
- PHP : Backend scripting
- MariaDB (MySQL) : Database
- SSH : Secure server access
- PHP MySQLi : Database connectivity
## Implementation Steps 
### Step 1. Create EC2 Instance
- Launched EC2 instance.
- Allowed inbound ports:
    - 22 (SSH)
    - 80 (HTTP)

![alt text](instance.jpeg)
### Step 2. Connect to Server via SSH
```
ssh -i key.pem username@server-ip
```
### Step 3. Install Required Packages
- Installed nginx, mariadb , php.
```
sudo yum update
sudo yum install nginx mariadb105-server php -y
```
![alt text](ssh-install.jpeg)
### Step 4. Start & Enable Services
```
sudo systemctl start nginx mariadb php-fpm
sudo systemctl enable nginx mariadb php-fpm

```
### Step 5. Create Student Registration Form (signup.html)
```
cd /usr/share/nginx/html/
sudo vim signup.html
```
- Created signup page :
```
<!DOCTYPE html>
<html>
<head>
<title>Signup Form</title>
</head>
<body>
<h2>Signup Form</h2>
<form action="submit.php" method="post">
<label for="name">Name:</label><br>
<input type="text" id="name" name="name" required><br><br>

        <label for="email">Email:</label><br>
<input type="email" id="email" name="email" required><br><br>

        <label for="website">Website:</label><br>
<input type="url" id="website" name="website"><br><br>

        <label for="comment">Comment:</label><br>
<textarea id="comment" name="comment" rows="4" cols="50"></textarea><br><br>

        <label>Gender:</label><br>
<input type="radio" id="female" name="gender" value="female" required>
<label for="female">Female</label><br>

        <input type="radio" id="male" name="gender" value="male">
<label for="male">Male</label><br>

        <input type="radio" id="other" name="gender" value="other">
<label for="other">Other</label><br><br>

        <input type="submit" value="Submit">
</form>
</body>
</html>
```
![alt text](<signup,submit ,mysql.jpeg>)
### Step 6. Create Data Submission Script (submit.php)
```
sudo vim submit.php
```
- Created submission script :
``` 
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);
 
$name = $_POST['name'];
$email = $_POST['email'];
$website = $_POST['website'];
$comment = $_POST['comment'];
$gender = $_POST['gender'];
 
// Database connection
$servername = "localhost";
$username = "root";
$password = "root";
$dbname = "FCT";
 
// Create connection
$conn = mysqli_connect($servername, $username, $password, $dbname);
 
// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
 
// Insert query
$sql = "INSERT INTO users (name, email, website, comment, gender)
        VALUES ('$name', '$email', '$website', '$comment', '$gender')";
?>
 
<!DOCTYPE html>
<html>
<head>
<title>Form Submission Result</title>
</head>
<body>
<?php
    if (mysqli_query($conn, $sql)) {
        echo "<h2>✅ New record created successfully!</h2>";
        echo "<h3>Submitted Information:</h3>";
        echo "<ul>";
        echo "<li><strong>Name:</strong> " . htmlspecialchars($name) . "</li>";
        echo "<li><strong>Email:</strong> " . htmlspecialchars($email) . "</li>";
        echo "<li><strong>Website:</strong> " . htmlspecialchars($website) . "</li>";
        echo "<li><strong>Comment:</strong> " . htmlspecialchars($comment) . "</li>";
        echo "<li><strong>Gender:</strong> " . htmlspecialchars($gender) . "</li>";
        echo "</ul>";
    } else {
        echo "<h3>❌ Error: " . $sql . "<br>" . mysqli_error($conn) . "</h3>";
    }
 
    mysqli_close($conn);
    ?>
</body>
</html>
```
### Step 7. Create Database & Table
1. Login to MySQL :
```
sudo mysql
alter user root@localhost identified by 'root' ;
```
2. Created database :
```
CREATE DATABASE FCT;
USE FCT;
```
3. Created student table:
```
CREATE TABLE student (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    website VARCHAR(300),
    comment VARCHAR(300),
    gender VARCHAR(10),
    unique (email)
);
desc student;
```
4. Exit MySQL:
```
 EXIT; 
```
![alt text](db-fct-table.jpeg)
### Step 8. Install php Connector 
- Connects PHP with the Database
```
sudo yum install php8.4-mysqlnd.x86_64 -y
```
### Step 9. Restart Services
```
sudo systemctl restart nginx mariadb php-fpm
```
![alt text](nginx.jpeg)
### Step 10. Verify PHP Installation
- Confirmed MYSQLi extension is enabled .
```
php -v
php -m | grep mysqli
```
![alt text](php-check.jpeg)
### Step 11. Access Application via Browser
```
http://<SERVER-IP>/signup.html
```
![alt text](signup-page.jpeg)
- Filled in student details
- Submit form
- Data gets inserted into the database

![alt text](signup-form.jpeg)
![alt text](record-created.jpeg)
![alt text](signup-2.jpeg)
![alt text](record-2.jpeg)
### Step 12. Verification
Verified inserted records:
```
sudo mysql -u root -p
USE FCT;
SELECT * FROM student;
```
![alt text](check2.jpeg)
## Outcome 
- Successfully deployed a PHP-based web application
- Student data stored in MariaDB
- Verified end-to-end data flow
## Common Troubleshooting

| Issue      | Solution        |
| :--- | :--- |
| Blank page  | Check PHP installation |
| DB connection error | Verify credentials |
|mysqli not found |Install php-mysql |
|   403 Forbidden  |Check permissions in /var/www/html          |
### Conclusion
This project successfully demonstrates the deployment of a Student Registration Form using Nginx, PHP, and MariaDB on a Linux server.
The application allows users to submit student details through a web form, and the data is stored securely in a database. This project tells , how to set up a server, install required services, create a database, and connect a web application to it.
