# Project-09 : WordPress Website Deployment, Backup, and Restoration

## Objective

The objective of this project was to deploy a WordPress website locally using Ubuntu, Apache, MySQL, and PHP, create a complete backup of the application, remove the website along with related dependencies, and restore the website successfully using the backup files.

---

# Technologies Used

* Ubuntu Linux
* Apache2
* MySQL
* PHP
* WordPress

---

# Step 1: WordPress Website Development

Initially, the Ubuntu system was updated and the required packages such as Apache, MySQL, PHP, and WordPress dependencies were installed.

## Apache Installation

```bash
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

Apache was used as the web server to host the WordPress website.

---

## MySQL Installation

```bash
sudo apt install mysql-server -y
sudo systemctl start mysql
sudo systemctl enable mysql
```

MySQL was used to store WordPress database records.

---

## PHP Installation

```bash
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip unzip wget -y
```

PHP and its required modules were installed for WordPress functionality.

---

## Database Creation

```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```

A dedicated MySQL database and user were created for WordPress.

---

## WordPress Installation

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/
```

WordPress files were downloaded and copied into Apache’s web directory.

---

## WordPress Configuration

```bash
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Database details were configured inside the `wp-config.php` file.

After configuration, WordPress installation was completed through the browser using:

```text
http://localhost
```

A suitable WordPress theme was applied and the name **“Vaisakh J”** was displayed on the homepage.

---

# Step 2: Website Backup

A complete backup of the WordPress application was created.

The backup included:

* Website files and folders
* Database backup
* Apache configuration files

---

## Website Files Backup

```bash
sudo tar -czvf ~/wordpress_backup/wordpress_files_backup.tar.gz /var/www/html
```

This command compressed the complete WordPress website files into a backup archive.

---

## Database Backup

```bash
mysqldump --no-tablespaces -u wpuser -p wordpress_db > ~/wordpress_backup/wordpress_db_backup.sql
```

This command exported the complete WordPress database into an SQL backup file.

---

## Apache Configuration Backup

```bash
sudo cp /etc/apache2/sites-available/000-default.conf ~/wordpress_backup/
```

Apache configuration was also backed up.

---

# Step 3: Website Removal

To validate disaster recovery procedures, the complete WordPress application and dependencies were removed.

---

## Remove Website Files

```bash
sudo rm -rf /var/www/html/*
```

This removed all WordPress website files.

---

## Remove Database

```sql
DROP DATABASE wordpress_db;
DROP USER 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```

This removed the WordPress database and user.

---

## Remove Apache, PHP, and MySQL

```bash
sudo apt purge apache2 apache2-bin apache2-data apache2-utils -y
sudo apt purge php* libapache2-mod-php* -y
sudo apt autoremove --purge -y
```

All related dependencies and configurations were removed successfully.

---

# Step 4: Website Restoration

After removal, Apache, MySQL, and PHP were reinstalled.

---

## Restore Website Files

```bash
sudo tar -xzvf ~/wordpress_backup/wordpress_files_backup.tar.gz -C /
```

This restored the WordPress website files from backup.

---

## Restore Database

```bash
mysql -u wpuser -p wordpress_db < ~/wordpress_backup/wordpress_db_backup.sql
```

This restored the MySQL database backup.

---

## Restart Services

```bash
sudo systemctl restart apache2
sudo systemctl restart mysql
```

Apache and MySQL services were restarted after restoration.

---

# Verification

The following verifications were completed successfully:

* Website accessible through `http://localhost`
* WordPress theme restored successfully
* Website content restored
* Database restored successfully
* WordPress admin dashboard working properly
* Displayed name “Vaisakh J” remained intact after restoration

---

# Screenshots

All important screenshots related to:

* Installation
* Backup
* Removal
* Restoration
* Verification

are available inside the `screenshots/` folder.

---

# Conclusion

This project provided practical experience in:

* WordPress deployment
* LAMP stack configuration
* Website backup and restoration
* Database backup and recovery
* Linux service management
* Disaster recovery validation

The project was completed successfully with full restoration of website functionality and data integrity.
