# Lab 2: SSL Certificate
 
## Step 1: ติดตั้ง Nginx
 
```bash
sudo apt update
# อัพเดท package list
 
sudo apt install -y nginx
# ติดตั้ง Nginx web server
 
sudo systemctl start nginx
# เปิด Nginx ทันที
 
sudo systemctl enable nginx
# ตั้งให้ Nginx เปิดอัตโนมัติเมื่อ reboot
 
sudo systemctl status nginx
# ตรวจสอบว่า Nginx ทำงานอยู่ (ควรเห็น active running)
```
 
---
 
## Step 2: สร้าง Self-signed SSL Certificate
 
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-selfsigned.key \
  -out /etc/ssl/certs/nginx-selfsigned.crt
```
 
| Option | ความหมาย |
|---|---|
| `openssl req` | สร้าง certificate request |
| `-x509` | สร้างเป็น self-signed certificate |
| `-nodes` | ไม่ต้องใส่ password สำหรับ private key |
| `-days 365` | certificate มีอายุ 365 วัน |
| `-newkey rsa:2048` | สร้าง private key แบบ RSA ขนาด 2048 bit |
| `-keyout` | เก็บ private key ไว้ที่นี่ |
| `-out` | เก็บ certificate ไว้ที่นี่ |
 
---
 
## Step 3: ตั้งค่า Nginx ให้ใช้ SSL
 
เปิดไฟล์ config ของ Nginx เพื่อแก้ไข:
 
```bash
sudo nano /etc/nginx/sites-available/default
```
 
แก้ไข config ให้เป็นดังนี้:
 
```nginx
server {
    listen 443 ssl;
    # รับ connection ที่ port 443 (HTTPS)
 
    server_name localhost;
    # ชื่อ domain ที่ใช้
 
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    # บอก Nginx ว่า certificate อยู่ที่ไหน
 
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    # บอก Nginx ว่า private key อยู่ที่ไหน
 
    location / {
        root /var/www/html;
        # folder ที่เก็บไฟล์ website
 
        index index.html;
        # ไฟล์ default ที่แสดง
    }
}
 
server {
    listen 80;
    # รับ connection ที่ port 80 (HTTP)
 
    server_name localhost;
 
    return 301 https://$host$request_uri;
    # redirect ทุก HTTP ไปเป็น HTTPS อัตโนมัติ
}
```
 
ทดสอบและ restart Nginx:
 
```bash
sudo nginx -t
# ทดสอบว่า config ถูกต้องไหม
 
sudo systemctl restart nginx
# restart Nginx เพื่อใช้ config ใหม่
```
 
---
 
## Step 4: Task 2.1 — Bash Script
 
สร้างไฟล์:
 
```bash
mkdir -p ~/SSL-lab
# สร้าง folder SSL-lab
 
nano ~/SSL-lab/replace-ssl.sh
# สร้างไฟล์ script
 
```
 
```bash
#!/bin/bash
# บอกว่าไฟล์นี้เป็น Bash script
 
# Variables
KEY="/etc/ssl/private/nginx-selfsigned.key"
CRT="/etc/ssl/certs/nginx-selfsigned.crt"
DAYS=365
# กำหนดตัวแปร path ของ key, certificate และอายุ certificate
 
echo "=== SSL Certificate Replacement Script ==="
 
# Backup old certificate
echo "[1/4] Backing up old certificate..."
sudo cp $CRT ${CRT}.bak
sudo cp $KEY ${KEY}.bak
# สำรอง certificate และ key เก่าไว้ก่อน (ต่อท้ายด้วย .bak)
 
# Generate new certificate
echo "[2/4] Generating new SSL certificate..."
sudo openssl req -x509 -nodes -days $DAYS -newkey rsa:2048 \
  -keyout $KEY \
  -out $CRT \
  -subj "/C=TH/ST=Bangkok/L=Bangkok/O=MyOrg/CN=localhost"
# สร้าง certificate ใหม่
# -subj คือข้อมูล certificate (ประเทศ, จังหวัด, องค์กร, domain)
 
# Test Nginx config
echo "[3/4] Testing Nginx configuration..."
sudo nginx -t
# ทดสอบว่า Nginx config ถูกต้องก่อน restart
 
# Restart Nginx
echo "[4/4] Restarting Nginx..."
sudo systemctl restart nginx
# restart Nginx เพื่อใช้ certificate ใหม่
 
echo "=== SSL Certificate Replaced Successfully! ==="
```

ให้สิทธิ์และรันสคริปต์:
 
```bash
chmod +x ~/SSL-lab/replace-ssl.sh
# ให้สิทธิ์รัน script ได้ (x = execute)
 
~/SSL-lab/replace-ssl.sh
# รัน script
```
 
รันสคริปต์:
 
```bash
chmod +x ~/SSL-lab/replace-ssl.sh
# ให้สิทธิ์รัน script ได้ (x = execute)
 
~/SSL-lab/replace-ssl.sh
# รัน script
```
 
---
 
## Step 5: Task 2.2 — Ansible Playbook
 
ติดตั้ง Ansible และสร้าง folder:
 
```bash
sudo apt install -y ansible
# ติดตั้ง Ansible
 
mkdir ~/SSL-lab/ansible && cd ~/SSL-lab/ansible
# สร้าง folder สำหรับเก็บ Ansible files
```
 
สร้างไฟล์ `replace-ssl.yml`:
 
```yaml
---
- name: Replace SSL Certificate
  hosts: localhost
  # รันบน localhost (เครื่องตัวเอง)
  become: yes
  # ใช้สิทธิ์ sudo
 
  vars:
    key_path: /etc/ssl/private/nginx-selfsigned.key
    crt_path: /etc/ssl/certs/nginx-selfsigned.crt
    days: 365
    # กำหนดตัวแปรที่ใช้ใน playbook
 
  tasks:
    - name: Backup old certificate
      copy:
        src: "{{ crt_path }}"
        dest: "{{ crt_path }}.bak"
        remote_src: yes
      # สำรอง certificate เก่าไว้
 
    - name: Backup old key
      copy:
        src: "{{ key_path }}"
        dest: "{{ key_path }}.bak"
        remote_src: yes
      # สำรอง key เก่าไว้
 
    - name: Generate new SSL certificate
      command: >
        openssl req -x509 -nodes -days {{ days }} -newkey rsa:2048
        -keyout {{ key_path }}
        -out {{ crt_path }}
        -subj "/C=TH/ST=Bangkok/L=Bangkok/O=MyOrg/CN=localhost"
      # สร้าง certificate ใหม่ด้วย openssl
 
    - name: Test Nginx configuration
      command: nginx -t
      # ทดสอบ Nginx config
 
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
      # restart Nginx เพื่อใช้ certificate ใหม่
```
 
รัน Ansible Playbook:
 
```bash
ansible-playbook replace-ssl.yml
```
 
ผลลัพธ์ที่ควรเห็น:
 
| ค่า | ความหมาย |
|---|---|
| `ok=6` | Task สำเร็จทั้งหมด 6 task |
| `changed=5` | มีการเปลี่ยนแปลง 5 อย่าง |
| `failed=0` | ไม่มี error ✅ |
