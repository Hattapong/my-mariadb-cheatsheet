# คู่มือ MariaDB บน Ubuntu Server (Admin + Developer Cheatsheet)

> ใช้ได้กับ Ubuntu 20.04–24.04 และ MariaDB 10.x–11.x — ปรับให้สั้น กระชับ คัดลอกไปใช้ได้เลย

---

## 1) ติดตั้ง & เริ่มต้นระบบ
```bash
# ติดตั้ง
sudo apt update
sudo apt install -y mariadb-server mariadb-client

# สถานะบริการ
sudo systemctl status mariadb
sudo systemctl enable --now mariadb
sudo systemctl restart mariadb

# ตั้งค่าความปลอดภัยเบื้องต้น
sudo mysql_secure_installation
```

**ไฟล์สำคัญ**
- คอนฟิกหลัก: `/etc/mysql/mariadb.conf.d/50-server.cnf`
- โฟลเดอร์คอนฟิก: `/etc/mysql/mariadb.conf.d/`
- ดาต้าไดเรกทอรี: `/var/lib/mysql`
- ซ็อกเก็ต: `/run/mysqld/mysqld.sock`
- ล็อก (มักไป syslog/journal): `journalctl -u mariadb`, หรือ `/var/log/mysql/error.log`

---

## 2) คอนฟิกแนะนำ (UTF-8, Performance, Logs)

แก้ไฟล์: `/etc/mysql/mariadb.conf.d/50-server.cnf` แล้ว `sudo systemctl restart mariadb`

```ini
[mysqld]
# การเข้ารหัส
character-set-server = utf8mb4
collation-server     = utf8mb4_unicode_ci

# InnoDB (ปรับตาม RAM: ตัวอย่างเครื่อง 2–4GB)
innodb_buffer_pool_size = 1G
innodb_log_file_size    = 256M
innodb_flush_method     = O_DIRECT
innodb_flush_log_at_trx_commit = 1   # 1=ปลอดภัยสุด, 2/0=เร็วกว่าเสี่ยงกว่า

# เชื่อมต่อ
max_connections = 200
wait_timeout    = 28800
interactive_timeout = 28800

# Slow queries
slow_query_log      = 1
slow_query_log_file = /var/log/mysql/mariadb-slow.log
long_query_time     = 1  # วินาที

# Binlog (หากต้องการ Point-in-Time Recovery/Replication)
server_id       = 1
log_bin         = /var/log/mysql/mariadb-bin
binlog_format   = ROW
expire_logs_days= 7
```

> เคล็ดลับ: ถ้าแก้ `innodb_log_file_size` ให้ `systemctl stop mariadb` ก่อน แล้วลบไฟล์ `ib_logfile*` ใน `/var/lib/mysql` (ระวัง!) จากนั้นค่อยสตาร์ตใหม่

---

## 3) การเข้าระบบ & สิทธิ์ผู้ใช้
```bash
# เข้าระบบ root ผ่าน UNIX socket (Ubuntu)
sudo mysql

# สร้าง DB/USER (สำหรับแอป)
CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'StrongP@ss!';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;

# เชื่อมจากเครื่องอื่น (production ควรกำหนด IP ต้นทางให้แคบ)
CREATE USER 'appuser'@'10.0.0.%' IDENTIFIED BY 'StrongP@ss!';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'10.0.0.%';
```

---

## 4) สำรอง/กู้คืน (Backup/Restore)

### วิธีง่าย (mysqldump)
```bash
# สำรองทั้งฐาน
mysqldump -u root -p --single-transaction --routines --triggers --events --hex-blob --databases appdb > appdb_$(date +%F).sql

# กู้คืน
mysql -u root -p < appdb_2025-10-30.sql
```

### วิธีเร็ว/ใหญ่ (mariabackup) — Hot Backup
```bash
sudo apt install -y mariadb-backup

# Full backup
sudo mariabackup --backup --target-dir=/backup/full_$(date +%F) --user=root

# Prepare (ก่อน restore)
sudo mariabackup --prepare --target-dir=/backup/full_2025-10-30

# Restore (ต้องหยุดบริการก่อน)
sudo systemctl stop mariadb
sudo rsync -a /backup/full_2025-10-30/ /var/lib/mysql/
sudo chown -R mysql:mysql /var/lib/mysql
sudo systemctl start mariadb
```

---

## 5) รีพลิเคชัน (Replication) แบบ GTID (ย่อที่สุด)

**บน Source (Primary)**
```sql
-- ใน my.cnf เปิด:
-- log_bin, server_id, gtid_strict_mode=ON (MariaDB ใช้ gtid_domain_id ถ้าหลายแหล่ง)
-- ตัวอย่างตั้งค่าเพิ่ม:
-- gtid_domain_id = 1
-- enforce_storage_engine = InnoDB

-- สร้าง user สำหรับรีพลิเคชัน
CREATE USER 'repl'@'10.0.0.%' IDENTIFIED BY 'Rep1!Pass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.0.0.%';
FLUSH PRIVILEGES;
```

**บน Replica**
```sql
STOP SLAVE;
CHANGE MASTER TO
  MASTER_HOST='10.0.0.10',
  MASTER_USER='repl',
  MASTER_PASSWORD='Rep1!Pass',
  MASTER_USE_GTID=slave_pos;
START SLAVE;

SHOW SLAVE STATUS\G
```

> หมายเหตุ: ใช้ `mariabackup` ทำ snapshot จาก source ไปลง replica จะสะอาด/เร็วกว่า dump

---

## 6) ไฟร์วอลล์ & SSL

```bash
# เปิดพอร์ตเฉพาะ subnet ภายใน (แนะนำอย่าเปิด public)
sudo ufw allow from 10.0.0.0/24 to any port 3306

# ตรวจการฟังพอร์ต
ss -lntp | grep 3306
```

**SSL ระหว่างแอป ↔ DB**
- สร้าง/ติดตั้ง cert แล้วเพิ่มใน `50-server.cnf`:
```ini
[mysqld]
ssl_cert = /etc/mysql/ssl/server.crt
ssl_key  = /etc/mysql/ssl/server.key
ssl_ca   = /etc/mysql/ssl/ca.crt
```
- บังคับ client ใช้ SSL:
```sql
REQUIRE SSL;             -- ใส่ใน GRANT หรือ ALTER USER
```

---

## 7) คำสั่งแอดมินที่ใช้บ่อย
```sql
-- สถานะทั่วไป
SHOW VARIABLES LIKE 'version%';
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW PROCESSLIST;

-- โพรไฟล์/ดีบัก
SET profiling=1; /* บางรุ่นอาจไม่รองรับ ให้ใช้ performance_schema */
SHOW PROFILES;

-- InnoDB diagnostic
SHOW ENGINE INNODB STATUS\G

-- ล็อกสโลว์
SHOW VARIABLES LIKE 'slow_query%';
```

**บน OS**
```bash
journalctl -u mariadb -e
tail -f /var/log/mysql/mariadb-slow.log
```

---

## 8) สำหรับ Developer (Query + Schema + Index)

### พื้นฐาน DDL/DML
```sql
-- ตารางตัวอย่าง
CREATE TABLE orders (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  status TINYINT NOT NULL,
  total_cents INT NOT NULL,
  created_at DATETIME NOT NULL,
  KEY idx_user_status_created (user_id, status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ธุรกรรม
START TRANSACTION;
  UPDATE accounts SET balance=balance-1000 WHERE id=1;
  UPDATE accounts SET balance=balance+1000 WHERE id=2;
COMMIT;
-- หรือ ROLLBACK;
```

### Isolation levels
```sql
SET SESSION tx_isolation='READ COMMITTED';     -- แนะนำทั่วไป
-- ตัวเลือก: READ UNCOMMITTED | READ COMMITTED | REPEATABLE-READ (default) | SERIALIZABLE
```

### การวิเคราะห์คิวรี
```sql
EXPLAIN ANALYZE
SELECT user_id, SUM(total_cents)
FROM orders
WHERE status=1 AND created_at >= NOW() - INTERVAL 30 DAY
GROUP BY user_id
ORDER BY SUM(total_cents) DESC
LIMIT 50;
```

### ทิปการทำดัชนี
- เงื่อนไขใน `WHERE`/`JOIN` อยู่ซ้ายของ composite index
- ใช้ `Covering index` ถ้าคิวรีอ่านคอลัมน์น้อย
- เลี่ยง `SELECT *` ในคิวรีหนัก
- เก็บวันที่/เวลาเป็น `DATETIME` หรือ `TIMESTAMP` ให้เหมาะกับ use case

---

## 9) การดูแลรักษา (Maintenance)

```bash
# ตรวจ table fragmentation (แนวทางคร่าว ๆ)
mysqlcheck -u root -p --optimize --databases appdb

# ตรวจ/ซ่อม (MyISAM เท่านั้น; InnoDB ไม่แนะนำ)
mysqlcheck -u root -p --auto-repair appdb
```

**หมุนเวียน slow log**
```bash
sudo logrotate -f /etc/logrotate.d/mysql-server
```

**ลดขนาด binlog เก่า**
```sql
PURGE BINARY LOGS BEFORE DATE(NOW() - INTERVAL 7 DAY);
```

---

## 10) การเชื่อมต่อจากโค้ด (สั้น ๆ)

**PHP PDO**
```php
$pdo = new PDO(
  'mysql:host=127.0.0.1;port=3306;dbname=appdb;charset=utf8mb4',
  'appuser',
  'StrongP@ss!',
  [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
);
```

**Python (pymysql)**
```python
import pymysql
conn = pymysql.connect(
    host="127.0.0.1", user="appuser", password="StrongP@ss!",
    db="appdb", charset="utf8mb4", cursorclass=pymysql.cursors.DictCursor,
    ssl={"ssl": {}}  # ถ้าบังคับ SSL
)
```

---

## 11) ปัญหาพบบ่อย & วิธีแก้ไว
- **เข้า root ไม่ได้** (Ubuntu ใช้ auth_socket): `sudo mysql` แทนการใช้รหัสผ่าน แล้ว `ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewP@ss';`
- **bind-address ทำให้ต่อจากภายนอกไม่ได้**: แก้ `bind-address = 0.0.0.0` (หรือเฉพาะ IP), ตั้งไฟร์วอลล์ให้ปลอดภัย
- **“Table is marked as crashed”**: (MyISAM) ใช้ `REPAIR TABLE t;` — แนะนำย้ายเป็น InnoDB
- **ช้าเพราะไม่มีดัชนี**: `EXPLAIN`, เปิด `slow_query_log`, เพิ่มดัชนีที่สอดคล้องคิวรี
- **RAM เต็ม/สวอป**: ลด `innodb_buffer_pool_size`, ตรวจคิวรีหนัก/connection รั่ว

---

## 12) สคริปต์ตรวจสุขภาพเร็ว ๆ (คัดลอกไปรัน)
```bash
mysql -e "
SHOW VARIABLES LIKE 'version%';
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL STATUS LIKE 'Uptime';
SHOW GLOBAL STATUS LIKE 'Questions';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read_requests';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_reads';
"
```
> ดูสัดส่วน `Innodb_buffer_pool_reads` ต่ำ ๆ = แคชพอ

---

## 13) โครง my.cnf (ย่อ) สำหรับ VPS 2–4GB
```ini
[client]
default-character-set = utf8mb4

[mysqld]
user = mysql
pid-file = /run/mysqld/mysqld.pid
socket  = /run/mysqld/mysqld.sock
datadir = /var/lib/mysql
bind-address = 0.0.0.0

character-set-server = utf8mb4
collation-server     = utf8mb4_unicode_ci

innodb_buffer_pool_size = 1G
innodb_log_file_size    = 256M
innodb_flush_method     = O_DIRECT
innodb_flush_log_at_trx_commit = 1

max_connections = 200
thread_cache_size = 64

log_error = /var/log/mysql/error.log
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mariadb-slow.log
long_query_time = 1

# Replication / PITR (ต้องการค่อยเปิด)
# server_id = 1
# log_bin = /var/log/mysql/mariadb-bin
# binlog_format = ROW
# expire_logs_days = 7
```
