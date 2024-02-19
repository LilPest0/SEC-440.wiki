# Web Application and Database Redundancy

## Part 1: Database Redundancy

### u1,2,3 Setup
```
sudo hostnamectl set-hostname db0x-benji
```
- Connect each box to LAN network adapter
- Set hostnames to `db01-benji`, `db02-benji`, & `db03-benji`, respectively

### Networking for new db Boxes

- On each db0x Box-
```
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/bc4d399c-8a1e-4a4a-b93c-6055344a9aa5)

Scheme:

- db01-benji - 10.0.5.201
- db02-benji - 10.0.5.202
- db03-benji - 10.0.5.203

- On each box:
```
sudo apt clean
sudo apt install mariadb-server
sudo apt install galera-4
sudo nano /etc/mysql/mariadb.conf.d/60-galera.cnf
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b20c413f-9ad8-4374-81e9-51ef07fdcaf4)

```
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
- Comment out `#bind-address = 127.0.0.1`
- Exit and save

![image](https://github.com/LilPest0/SEC-440/assets/90120192/32f8b499-f30d-4012-849e-be68a1f27bd9)

- Once galera cluster is working, on u1 run `mariadb-secure-installation` to secure your database and set a root password (can allow root remote logins).  It should synchronize across u2 and u3.  Test by accessing mysql `sudo mysql -u root -p` with your new password on each server

![image](https://github.com/LilPest0/SEC-440/assets/90120192/cbc036ec-205f-467f-a3bb-97201952ad0a)

- Stop MariaDB on all 3 boxes to make new cluster
```
systemctl stop mariadb
```

- On u1:
```
sudo galera_new_cluster
sudo systemctl status mariadb
```

- On u2 and u3:
```
sudo systemctl start mariadb
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/42c0e8bc-68f6-45d1-8a0e-9511808a9afc)

### Configure haproxy on ha1, ha2 to be the SQL  load balancer for u1, u2, u3
- On ha1&2:
```
sudo nano /etc/haproxy/haproxy.cfg
```

- Add this on to the end

![image](https://github.com/LilPest0/SEC-440/assets/90120192/e236640f-a343-496e-b191-8014598c18bd)

On both ha1&2

```
sudo systemctl restart haproxy

```

## Part 2: Tiered Web Application

Current status:

![image](https://github.com/LilPest0/SEC-440/assets/90120192/3537e27c-8d56-4afb-979b-9e21cdad8a67)


### Step 1: Prep web servers (web01/02) with PHP with MySQL support
- On web01&02:
```
setsebool -P httpd_can_network_connect_db on
sudo yum install php php-mysql
sudo systemctl restart httpd.service
sudo mysql_secure_installation
```

- Create a new PHP file under the /var/www/html directory (on 1 of the 2 boxes):
```
sudo nano /var/www/html/info.php
```

- When the file opens, type in the following code:
```
<?php
phpinfo();
    ?>
```

![image](https://github.com/LilPest0/SEC-440/assets/90120192/87586128-8efc-4a02-892c-74cd08c97211)

To verify it worked, type this URL in your browser on xubuntu-wan:
`http://10.0.5.100/info.php`

### Step 2: Create a MySQL/Maria DB

I made a shark database for this project.

On u1:
```
sudo mysql
CREATE DATABASE shark_species;
USE shark_species;

CREATE TABLE sharks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    species VARCHAR(100) NOT NULL,
    scientific_name VARCHAR(255) NOT NULL,
    average_size VARCHAR(50),
    habitat VARCHAR(100),
    description TEXT
);

```

Insert data
```
INSERT INTO sharks (species, scientific_name, average_size, habitat, description)
VALUES
    ('Great White Shark', 'Carcharodon carcharias', 'Up to 6 meters', 'Oceans worldwide', 'The great white shark is notable for its size, with mature individuals growing up to 6.4 m in length and 3,324 kg in weight.'),
    ('Hammerhead Shark', 'Sphyrnidae', 'Up to 6 meters', 'Tropical and warm temperate waters worldwide', 'Hammerhead sharks are known for their distinctive, flattened heads, which are shaped like a double-sided mallet, called a cephalofoil.'),
    ('Whale Shark', 'Rhincodon typus', 'Up to 18 meters', 'Tropical and warm oceans', 'The whale shark is the largest known extant fish species, reaching up to 12.65 m (41.5 ft) in length. Despite its size, the whale shark feeds only on plankton and small fish through filter feeding.');

```

### Step 3: PHP and MySQL Integration

On both Web01 and Web02, create a PHP script to interact with the MySQL database and display the shark species information.

```
<?php
$servername = "10.0.5.201"; 
$username = "benji";
$password = "password";
$dbname = "shark_species";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Fetch data from the database
$sql = "SELECT * FROM sharks";
$result = $conn->query($sql);

if ($result->num_rows > 0) {
    // Output data of each row
    while($row = $result->fetch_assoc()) {
        echo "Species: " . $row["species"]. "<br>";
        echo "Scientific Name: " . $row["scientific_name"]. "<br>";
        echo "Average Size: " . $row["average_size"]. "<br>";
        echo "Habitat: " . $row["habitat"]. "<br>";
        echo "Description: " . $row["description"]. "<br><br>";
    }
} else {
    echo "0 results";
}
$conn->close();
?>

```

- Name the script 'sharks.php' and place it in '/var/www/html/'
- On u1:
```
GRANT ALL PRIVILEGES ON *.* TO 'benji'@'10.0.5.100' IDENTIFIED BY 'password' WITH GRANT OPTION;
GRANT ALL PRIVILEGES ON *.* TO 'benji'@'10.0.5.101' IDENTIFIED BY 'password' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

- Access the web application through your web browser by visiting http://10.0.5.100/sharks.php and http://10.0.5.101/sharks.php. You should see a list of shark species retrieved from the synchronized MySQL databases on u1, u2, and u3.

![image](https://github.com/LilPest0/SEC-440/assets/90120192/b51c4c37-13d4-407d-983a-322011a84416)










