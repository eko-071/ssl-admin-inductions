# Task 4

## User and Permission Management

### Creating Users

1. Create regular exam users:

```bash
sudo useradd -m exam_1
sudo useradd -m exam_2
sudo useradd -m exam_3
```

2. Create examadmin with sudo privileges:

```bash
sudo useradd -m examadmin
sudo usermod -aG sudo examadmin
```

3. Create examaudit:

```bash
sudo useradd -m examaudit
```

4. Verify all users were created:

```bash
cat /etc/passwd | grep exam
```

Expected output:

```
exam_1:x:1001:1001::/home/exam_1:/bin/bash
exam_2:x:1002:1002::/home/exam_2:/bin/bash
exam_3:x:1003:1003::/home/exam_3:/bin/bash
examadmin:x:1004:1004::/home/examadmin:/bin/bash
examaudit:x:1005:1005::/home/examaudit:/bin/bash
```

### Home Directory Security

1. Lock down each user's home directory:

```bash
sudo chmod 700 /home/exam_1
sudo chmod 700 /home/exam_2
sudo chmod 700 /home/exam_3
sudo chmod 700 /home/examadmin
sudo chmod 700 /home/examaudit
```

2. Install ACL tools:

```bash
sudo apt install acl
```

3. Grant examaudit read access to exam user home directories:

```bash
sudo setfacl -m u:examaudit:rx /home/exam_1
sudo setfacl -m u:examaudit:rx /home/exam_2
sudo setfacl -m u:examaudit:rx /home/exam_3
```

4. Grant examadmin read access to exam user home directories (needed for backup script):

```bash
sudo setfacl -m u:examadmin:rx /home/exam_1
sudo setfacl -m u:examadmin:rx /home/exam_2
sudo setfacl -m u:examadmin:rx /home/exam_3
```

5. Verify ACLs are set correctly:

```bash
sudo getfacl /home/exam_1
```

Expected output:

```
# file: home/exam_1
# owner: exam_1
# group: exam_1
user::rwx
user:examadmin:r-x
user:examaudit:r-x
group::---
mask::r-x
other::---
```

### Backup Script

1. Create the script:

```bash
sudo vim /usr/local/bin/backup_exam_users.sh
```

Write the following:

```bash
#!/bin/bash

BACKUP_DIR="/var/backups/exam_users"
DATE=$(date +%Y-%m-%d)

mkdir -p "$BACKUP_DIR"

for user in exam_1 exam_2 exam_3; do
    tar -czf "$BACKUP_DIR/${user}_${DATE}.tar.gz" /home/$user
    echo "Backed up $user"
done

echo "Backup complete: $DATE"
```

2. Setting ownership and permissions so only examadmin can run it:

```bash
sudo chown examadmin:examadmin /usr/local/bin/backup_exam_users.sh
sudo chmod 700 /usr/local/bin/backup_exam_users.sh
```

3. Creating secure backup directory:

```bash
sudo mkdir -p /var/backups/exam_users
sudo chown examadmin:examadmin /var/backups/exam_users
sudo chmod 700 /var/backups/exam_users
```

4. Test the script:

```bash
sudo -u examadmin /usr/local/bin/backup_exam_users.sh
```

Output:

```
tar: Removing leading `/' from member names
Backed up exam_1
tar: Removing leading `/' from member names
Backed up exam_2
tar: Removing leading `/' from member names
Backed up exam_3
Backup complete: 2026-04-03
```

5. Verify backups were created:

```bash
sudo ls /var/backups/exam_users/
```

6. Set up daily cron job under examadmin:

```bash
sudo crontab -u examadmin -e
```

Add this line:
```
0 5 * * * /usr/local/bin/backup_exam_users.sh
```

7. Verify cron job was saved:

```bash
sudo crontab -u examadmin -l
s```