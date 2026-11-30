# LAMP Offline: Installing a LAMP Stack on an Ubuntu Server Without Internet

A **group project** (Group 4, class TGEIO22) built at Escola Profissional Val do Rio while learning Ubuntu and Linux. It documents how to install a **LAMP** stack (Linux, Apache2, MySQL, PHP) plus **phpMyAdmin** on a server with **no Internet access**, using a USB drive as the source of every `.deb` package.

> Educational project. The credentials below are the lab values used in class. Do not reuse them in production.

## Authors
Group 4, class TGEIO22:
- Duarte Alves (n.º 5309)
- Tiago Pires (n.º 5324)
- Vasco Teixeira (n.º 5405)

## Repository layout
```text
.
├── README.md
└── packages/
    ├── apache.txt       # Apache2 packages, in install order
    ├── mysql.txt        # MySQL packages, in install order
    ├── php.txt          # PHP packages (installed together)
    └── phpmyadmin.txt   # phpMyAdmin packages (installed together)
```

## Hardware
| Component | Specification |
|---|---|
| CPU | Intel Core 2 Duo, 2.66 GHz |
| Storage | 1 TB |

## 1. Installing Ubuntu Server
1. The disk had to be wiped before installation. We used **E2B** with a Windows 10 installer, only to format the disk (Windows itself was never installed).
2. From a bootable USB drive created with **Ventoy** and the **Ubuntu Server 22.04** ISO, we started the Linux installation.
3. During setup we configured the server IP (`x.x.x.x`) and installed SSH (SSH ended up not being used).

## 2. Accessing the USB drive
With the drive plugged into the server, identify its device name:
```bash
lsblk
```
Create a mount point and mount the drive (here the drive was `sdb`):
```bash
sudo mkdir /mnt/usb
sudo mount /dev/<device-name> /mnt/usb    # e.g. /dev/sdb1
cd /mnt/usb
ls
```
To eject safely, leave the directory first, then unmount:
```bash
cd ~
sudo umount /mnt/usb
```
All `.deb` files were downloaded on another machine from [ubuntu.pkgs.org](https://ubuntu.pkgs.org) and copied to the drive. Packages must match Ubuntu 22.04 (jammy), amd64.

## 3. Apache2
The package list (version 2.4.52-1ubuntu4.9) is in [`packages/apache.txt`](packages/apache.txt), in install order.
```bash
cd /mnt/usb/<apache-folder>
sudo dpkg -i <package>.deb      # one by one, in the order of apache.txt
sudo dpkg -i apache2*.deb       # finally, check for missing dependencies
sudo systemctl status apache2
```
### Configuration
```bash
sudo nano /etc/apache2/apache2.conf
```
Add the following line at the end of the file:
```apache
ServerName <server-IP>
```
Save with `Ctrl+O`, exit with `Ctrl+X`, then allow Apache through the firewall:
```bash
sudo ufw allow in "Apache Full"
```
Browsing to the server IP should now show the default Apache page.

## 4. MySQL Server
Download `mysql-server_8.3.0-1ubuntu22.04_amd64.deb-bundle.tar` from the MySQL Community Server archive, copy it to the drive, mount the drive and extract it:
```bash
sudo tar -xvf mysql-server_8.3.0-1ubuntu22.04_amd64.deb-bundle.tar
ls
```
Install the packages **one at a time**, in the order of [`packages/mysql.txt`](packages/mysql.txt), so the machine is not overloaded:
```bash
sudo dpkg -i <package>.deb
```
- Packages marked `(ubuntu.pkgs.org)` are not in the bundle and must be downloaded separately.
- `mysql-community-server`: set the root password and choose **RECOMMENDED**.
- `mysql-server`: set the root password again and choose **RECOMMENDED**.

Root password used: `1234`

### Testing
```bash
sudo systemctl status mysql      # should be active (running)
sudo mysql -u root -p
```
At the `mysql>` prompt:
```sql
CREATE USER 'user'@'localhost' IDENTIFIED BY '1234';
GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
Use `EXIT;` or `Ctrl+D` to leave the client. `Ctrl+Z` only suspends the process.

## 5. PHP
Installed version: **PHP 8.1.2** (`php8.1`). The full package list is in [`packages/php.txt`](packages/php.txt). Put all the `.deb` files in one folder on the drive (for example `phplibra`) and install them together:
```bash
cd /mnt/usb/phplibra
sudo dpkg -i *.deb
php -v      # should report PHP 8.1.x
```
### Configuration
Inspect the configuration files (leave `vim` with `:q`):
```bash
sudo vim /etc/php/8.1/cli/php.ini
sudo vim /etc/php/8.1/apache2/php.ini
sudo nano /etc/apache2/mods-enabled/dir.conf
```
In `dir.conf`, `index.php` must come **before** `index.html` in `DirectoryIndex`. By default they are the other way around. Swap them, save, and restart Apache:
```apache
DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
```
```bash
sudo systemctl restart apache2
sudo systemctl status apache2
sudo nano /var/www/html/index.php
```
File content:
```php
<?php
phpinfo();
?>
```
### Mistakes we made (and fixed)
- We first wrote `<? php.info(); ?>`. It has a stray dot, and `php` must follow `<?` directly. The function is `phpinfo();`. We confirmed this by searching the syntax and by comparing with an example PHP file, which starts with `<?php` and ends with `?>`.
- We browsed to `http://<ip>/info.php`, but the file we created was `index.php`.

### Testing
Connect a network cable from the server to a network, then open `http://<server-IP>/index.php`. If the PHP information page appears, PHP is configured correctly. If another desktop on the same network cannot reach the server because of network restrictions, the test still works from an unrestricted machine.

## 6. phpMyAdmin
The full package list (49 packages, including `phpmyadmin_5.1.1+dfsg1-5ubuntu1_all.deb`) is in [`packages/phpmyadmin.txt`](packages/phpmyadmin.txt). Place the files in a folder on the drive (for example `phpmyadminlibra`):
```bash
cd /mnt/usb/phpmyadminlibra
sudo dpkg -i *.deb
```
- When asked to configure the database with `dbconfig-common`, select **No**.
- When asked for the web server, select **apache2**.

Edit the Apache configuration and, below `# Global configuration`, add:
```bash
sudo nano /etc/apache2/apache2.conf
```
```apache
Include /etc/phpmyadmin/apache.conf
```
```bash
sudo systemctl restart apache2
sudo systemctl status apache2
```
Open `http://<server-IP>/phpmyadmin/index.php` in a browser.

## 7. Changing the default web page
Copy your website to the drive, plug it into the server and mount it. Before changing anything, back up the current configuration files:
```bash
sudo cp /path/to/file.conf /path/to/file-backup.conf
```
Give `/var/www/html/` (owned by root) to the `www-data` user and group, and make sure Apache can read it:
```bash
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```
Edit `dir.conf` so your page comes first in `DirectoryIndex` (for `index.html`, put it before `index.php`):
```bash
sudo nano /etc/apache2/mods-enabled/dir.conf
```
Create a new site configuration:
```bash
sudo nano /etc/apache2/sites-available/mywebsite.conf
```
Example content (replace `yourdomain.com`; our group used `grupo4.com`):
```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com
    DocumentRoot /var/www/yourdomain.com
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
Create the document root and move the page in:
```bash
sudo mkdir /var/www/yourdomain.com
sudo mv /path/to/your/html-file.html /var/www/yourdomain.com/
```
Enable the new site, disable the default one, and restart Apache:
```bash
sudo a2ensite mywebsite.conf
sudo a2dissite 000-default.conf
sudo systemctl restart apache2
sudo systemctl status apache2
```
Open the server IP in a browser. If your `.html` page appears, the new default page works.

## 8. Creating a database
```bash
sudo mysql -u root -p
```
Enter the root password, then at the `mysql>` prompt:
```sql
CREATE DATABASE grupo4;
USE grupo4;
CREATE TABLE grupo4 (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(50),
    turma VARCHAR(20),
    numero VARCHAR(10)
);
INSERT INTO grupo4 (nome, turma, numero) VALUES ('Duarte Alves', 'TGEIO22', '5309');
INSERT INTO grupo4 (nome, turma, numero) VALUES ('Tiago Pires', 'TGEIO22', '5324');
INSERT INTO grupo4 (nome, turma, numero) VALUES ('Vasco Teixeira', 'TGEIO22', '5405');
SELECT * FROM grupo4;
```
The `SELECT` shows the rows, confirming the database was created.

## 9. Users, groups and permissions
### Create users
```bash
sudo useradd -m Tiago
sudo useradd -m Vasco
sudo useradd -m Duarte
sudo useradd -m Coordenador
sudo useradd -m RuiB
sudo useradd -m SilviaS
sudo tail /etc/passwd      # shows the last 10 lines
```
### Set passwords
| User | Password |
|---|---|
| Tiago | `123@Tiago` |
| Vasco | `123@Vasco` |
| Duarte | `123@Duarte` |
| Coordenador | `123@Admin` |
| RuiB | `123@RuiB` |
| SilviaS | `123@SilviaS` |

```bash
sudo passwd Tiago      # repeat for each user
sudo tail /etc/passwd
```
### Create groups and add members
```bash
sudo groupadd tg22
sudo groupadd Alunos
sudo tail /etc/group

sudo usermod -aG tg22 Tiago
sudo usermod -aG tg22 Vasco
sudo usermod -aG tg22 Duarte
sudo usermod -aG Alunos Tiago
sudo usermod -aG Alunos Vasco
sudo usermod -aG Alunos Duarte
sudo usermod -aG Alunos RuiB
sudo usermod -aG Alunos SilviaS
```
### Directories and permissions
```bash
cd /home/Coordenador
sudo mkdir /home/Coordenador/pt /home/Coordenador/mat
sudo mv /home/RuiB /home/Coordenador/mat
sudo mv /home/SilviaS /home/Coordenador/pt
sudo nano /home/Coordenador/mat/teste1.txt
sudo nano /home/Coordenador/pt/teste2.txt

sudo chown RuiB:Alunos /home/Coordenador/mat/teste1.txt
sudo chown SilviaS:Alunos /home/Coordenador/pt/teste2.txt

sudo chmod 770 /home/Coordenador/mat/teste1.txt
sudo chmod 770 /home/Coordenador/pt/teste2.txt

ls -l /home/Coordenador/mat
ls -l /home/Coordenador/pt
```
Mode `770` gives the owner and the group read, write and execute, and gives everyone else nothing.

## References
- https://httpd.apache.org/download.cgi
- https://ubuntu.pkgs.org
- W3Schools Online Web Tutorials
- MySQL Community Server downloads (archived versions)
- MySQL: A Quick Guide to Using the MySQL APT Repository
- Supporting YouTube tutorials and AI assistant sessions used during research
