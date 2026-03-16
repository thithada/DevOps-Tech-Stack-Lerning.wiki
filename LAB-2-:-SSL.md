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
 
<img width="1138" height="715" alt="image" src="https://github.com/user-attachments/assets/8ca5d9c6-1fc4-447c-9712-8f189aa811cd" />

---
 
## Step 2: สร้าง Self-signed SSL Certificate
 
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/nginx-selfsigned.key \
  -out /etc/ssl/certs/nginx-selfsigned.crt
```
<img width="1141" height="701" alt="image" src="https://github.com/user-attachments/assets/78d710be-7f8d-4624-b603-01d881d37057" />

 
| Option | ความหมาย |
|---|---|
| `openssl req` | สร้าง certificate request |
| `-x509` | สร้างเป็น self-signed certificate |
| `-nodes` | ไม่ต้องใส่ password สำหรับ private key |
| `-days 365` | certificate มีอายุ 365 วัน |
| `-newkey rsa:2048` | สร้าง private key แบบ RSA ขนาด 2048 bit |
| `-keyout` | เก็บ private key ไว้ที่นี่ |
| `-out` | เก็บ certificate ไว้ที่นี่ |

เช็ค SSL Certificate หมดอายุ
 
```bash
echo | openssl s_client -connect localhost:443 2>/dev/null | openssl x509 -noout -dates
```
 
<img width="871" height="88" alt="image" src="https://github.com/user-attachments/assets/fafd1492-c609-40cc-a0cf-ef530ffb6105" />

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
 
<img width="1155" height="718" alt="image" src="https://github.com/user-attachments/assets/d4b764da-de93-4ae9-b5b5-cd767435be11" />

ทดสอบและ restart Nginx:
 
```bash
sudo nginx -t
# ทดสอบว่า config ถูกต้องไหม
 
sudo systemctl restart nginx
# restart Nginx เพื่อใช้ config ใหม่
```
<img width="1158" height="711" alt="image" src="https://github.com/user-attachments/assets/b7ebf151-2d5e-4b9e-b5fa-052faa49be76" />

อย่าลืมเปิด firewall

```bash
sudo ufw allow 80
# port 80
 
sudo ufw allow 443
# port 443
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
เปิดไฟล์ config เพื่อแก้ไข:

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
<img width="1141" height="645" alt="image" src="https://github.com/user-attachments/assets/db492733-ef5e-4378-a9d1-72f5adee64e3" />


ให้สิทธิ์และรันสคริปต์:
 
```bash
chmod +x ~/SSL-lab/replace-ssl.sh
# ให้สิทธิ์รัน script ได้ (x = execute)
 
~/SSL-lab/replace-ssl.sh
# รัน script
```
 
<img width="873" height="458" alt="image" src="https://github.com/user-attachments/assets/462b26ee-1211-4cb5-99da-3809815379d5" />
---
 
## Step 5: Task 2.2 — Certbot (Let's Encrypt)

set domain
<img width="634" height="553" alt="image" src="https://github.com/user-attachments/assets/cbf9c8a1-5b7b-47f5-a9bf-7bfb3a5e3559" />
 
### 1. ติดตั้ง System Dependencies
 
```bash
sudo apt update
sudo apt install python3 python3-dev python3-venv libaugeas-dev gcc
# ติดตั้ง Python และ dependencies ที่ Certbot ต้องการ
```
 
### 2. ลบ Certbot เวอร์ชันเก่า (ถ้ามี)
 
```bash
sudo apt-get remove certbot
# ลบ certbot เก่าออกก่อน เพื่อป้องกัน conflict
```
 
### 3. สร้าง Python Virtual Environment
 
```bash
sudo python3 -m venv /opt/certbot/
# สร้าง virtual environment สำหรับ certbot
 
sudo /opt/certbot/bin/pip install --upgrade pip
# อัพเดท pip ให้เป็นเวอร์ชันล่าสุด
```
 
### 4. ติดตั้ง Certbot
 
```bash
sudo /opt/certbot/bin/pip install certbot certbot-nginx
# ติดตั้ง certbot และ plugin สำหรับ nginx
```
 
### 5. เตรียม Certbot Command
 
```bash
sudo ln -s /opt/certbot/bin/certbot /usr/local/bin/certbot
# สร้าง symlink เพื่อให้รัน certbot ได้จากทุกที่
```
 
### 6. ขอ Certificate
 
```bash
sudo certbot --nginx
# ขอ certificate และให้ certbot แก้ไข nginx config อัตโนมัติ
```
<img width="828" height="642" alt="image" src="https://github.com/user-attachments/assets/f162dca2-7821-4bbd-b79e-acc77a1be30a" />

 
### 7. ตรวจสอบผลลัพธ์
 
เปิดเบราว์เซอร์แล้วเข้า `https://yourwebsite.com/` ควรเห็น 🔒 ที่ address bar
 
<img width="898" height="186" alt="image" src="https://github.com/user-attachments/assets/198468ec-ed14-49cf-bea7-15687ddb63a6" />

 
> ถ้าเกิด error ให้รัน `sudo rm -rf /opt/certbot` แล้วติดตั้งใหม่ตั้งแต่ต้น
ข้อมูลจาก website : https://certbot.eff.org/