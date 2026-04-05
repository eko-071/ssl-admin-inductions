# Task 6

## Database Security

### Installing MariaDB

1. Install MariaDB:

```bash
sudo apt install mariadb-server
```

2. Verify it's running:

```bash
sudo systemctl status mariadb
```

Output:

```
● mariadb.service - MariaDB 10.6.23 database server
     Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
     Active: active (running) since Fri 2026-04-03 10:23:44 UTC
     Status: "Taking your SQL requests now..."
```

### Securing MariaDB

1. Run the secure installation script:

```bash
sudo mysql_secure_installation
```

I answered the prompts as follows:
- `Enter current password for root:`: press Enter
- `Switch to unix_socket authentication?`: N
- `Change the root password?`: Y, and then set the password as `maria_is_pretty_nice`
- `Remove anonymous users?`: Y
- `Disallow root login remotely?`: Y
- `Remove test database and access to it?`: Y
- `Reload privilege tables now?`: Y

2. Check if MariaDB is only listening on localhost:

```bash
sudo vim /etc/mysql/mariadb.conf.d/50-server.cnf
```

This line is present and uncommented:
```
bind-address = 127.0.0.1
```

This ensures MariaDB is not accessible from any external machine.

### Database and User Setup

1. Log into MariaDB:

```bash
sudo mysql -u root -p
```

2. Create the database:

```sql
CREATE DATABASE secure_onboarding;
```

3. Create a user with minimal privileges:

```sql
CREATE USER 'maria'@'localhost' IDENTIFIED BY 'maria_the_best';
```

4. Grant only the privileges needed on the database:

```sql
GRANT ALL PRIVILEGES ON secure_onboarding.* TO 'maria'@'localhost';
```

5. Apply changes:

```sql
FLUSH PRIVILEGES;
```

6. Verify the database was created:

```sql
SHOW DATABASES;
```

Output:
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| secure_onboarding  |
| sys                |
+--------------------+
```

7. Verifying user privileges:

```sql
SHOW GRANTS FOR 'maria'@'localhost';
```

Expected output:

```
+-------------------------------------------------------------------------------------------+
| Grants for maria@localhost                                                                |
+-------------------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `maria`@`localhost` IDENTIFIED BY PASSWORD '***'                   |
| GRANT ALL PRIVILEGES ON `secure_onboarding`.* TO `maria`@`localhost`                     |
+-------------------------------------------------------------------------------------------+

```

8. Exit MariaDB:

```sql
EXIT;
```

### Automated Database Backups

1. Create the backup script:

```bash
sudo vim /usr/local/bin/backup_mariadb.sh
```

Add the following:

```bash
#!/bin/bash

BACKUP_DIR="/var/backups/mariadb"
DATE=$(date +%Y-%m-%d)

mkdir -p "$BACKUP_DIR"

mysqldump -u root -p'maria_the_best' secure_onboarding | gzip > "$BACKUP_DIR/secure_onboarding_${DATE}.sql.gz"

echo "Database backup complete: $DATE"
```

2. Setting permissions:

```bash
sudo chmod 700 /usr/local/bin/backup_mariadb.sh
sudo chown root:root /usr/local/bin/backup_mariadb.sh
```

3. Create secure backup directory:
```bash
sudo mkdir -p /var/backups/mariadb
sudo chmod 700 /var/backups/mariadb
```

4. Test the script:

```bash
sudo /usr/local/bin/backup_mariadb.sh
```

Output:
```
Database backup complete: 2026-04-03
```

5. Verifying backup was created:

```bash
sudo ls -lh /var/backups/mariadb/
```

6. Setting up daily cron job under root:

```bash
sudo crontab -e
```

Add this line:

```
0 4 * * * /usr/local/bin/backup_mariadb.sh
```

7. Verify cron job was saved:

```bash
sudo crontab -l
```