<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker Lab - Task 1</h1>
<h2>Objective</h2>
<p>สร้าง Dockerfile และ build Docker image โดยใช้ Node.js application</p>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Oracle VirtualBox installed</li>
<li>Ubuntu Desktop 24.04 LTS ISO</li>
</ul>
<hr>
<h2>Step 1: Create VM in VirtualBox</h2>
<h3>1.1 ติดตั้ง VirtualBox</h3>
<ul>
<li>ดาวน์โหลด VirtualBox ได้ที่: https://www.virtualbox.org</li>
<li>ดาวน์โหลด Ubuntu Desktop ISO ได้ที่: https://ubuntu.com/download/desktop</li>
</ul>
<h3>1.2 สร้าง VM ใหม่</h3>
<ol>
<li>เปิด VirtualBox → Click <strong>New</strong></li>
<li>ตั้งค่าดังนี้:
<ul>
<li>Name: <code>ubuntu-docker</code></li>
<li>Type: <code>Linux</code></li>
<li>Version: <code>Ubuntu 64-bit</code></li>
</ul>
</li>
<li>RAM: <code>4096 MB</code> (แนะนำ 4GB ขึ้นไป)</li>
<li>Hard Disk: เลือก <code>Create a virtual hard disk now</code> → ขนาด <code>25 GB</code></li>
</ol>
<h3>1.3 แนบ ISO และติดตั้ง Ubuntu</h3>
<ol>
<li>คลิกขวาที่ VM → <strong>Settings</strong></li>
<li>ไปที่ <strong>Storage</strong> → คลิก <strong>Empty</strong> ใต้ Controller: IDE</li>
<li>คลิก icon แผ่นซีดี → <strong>Choose a disk file...</strong></li>
<li>เลือกไฟล์ Ubuntu ISO ที่โหลดมา → <strong>OK</strong></li>
<li>กด <strong>Start</strong> แล้วติดตั้ง Ubuntu ตามขั้นตอน</li>
<li>ตั้ง username/password ที่จำได้ เช่น:
<ul>
<li>Username: <code>tomas</code></li>
<li>Password: <code>1234</code></li>
</ul>
</li>
</ol>
<blockquote>
<p>⚠️ <strong>หมายเหตุ:</strong> จดจำ username/password ไว้ด้วย เพราะจะใช้บ่อย</p>
</blockquote>
<hr>
<h2>Step 2: Install Docker</h2>
<p>เปิด Terminal ใน Ubuntu แล้วรันคำสั่งทีละบรรทัด</p>
<h3>2.1 อัปเดต package list</h3>
<pre><code class="language-bash">sudo apt update
</code></pre>
<h3>2.2 ติดตั้ง Docker</h3>
<pre><code class="language-bash">sudo apt install -y docker.io
</code></pre>
<blockquote>
<p>Docker.io คือ package Docker ที่มีใน Ubuntu repository โดยตรง</p>
</blockquote>
<h3>2.3 เปิดใช้งาน Docker service</h3>
<pre><code class="language-bash">sudo systemctl enable docker   # ให้ Docker เปิดอัตโนมัติตอน boot
sudo systemctl start docker    # เริ่ม Docker ทันที
</code></pre>
<h3>2.4 ให้ user ปัจจุบันใช้ Docker ได้โดยไม่ต้อง sudo</h3>
<pre><code class="language-bash">sudo usermod -aG docker $USER
newgrp docker
</code></pre>
<blockquote>
<p>ถ้าไม่รันคำสั่งนี้ จะต้องพิมพ์ <code>sudo</code> นำหน้าทุกคำสั่ง Docker</p>
</blockquote>
<h3>2.5 ตรวจสอบการติดตั้ง</h3>
<pre><code class="language-bash">docker --version
</code></pre>
<p>ถ้าขึ้น <code>Docker version xx.xx.xx</code> แสดงว่าติดตั้งสำเร็จ ✅</p>
<hr>
<h2>Step 3: Create Node.js App</h2>
<h3>3.1 สร้างและเข้า folder</h3>
<pre><code class="language-bash">mkdir docker-app &amp;&amp; cd docker-app
</code></pre>
<blockquote>
<p><code>mkdir</code> = สร้าง folder, <code>cd</code> = เข้าไปใน folder</p>
</blockquote>
<h3>3.2 สร้างไฟล์ <code>app.js</code></h3>
<p>นี่คือตัว application จริงๆ เป็น HTTP server ที่รันบน port 3000</p>
<pre><code class="language-bash">cat &gt; app.js &lt;&lt; 'EOF'
const http = require('http');

const server = http.createServer((req, res) =&gt; {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from Docker!\n');
});

server.listen(3000, () =&gt; {
  console.log('Server running on port 3000');
});
EOF
</code></pre>
<h3>3.3 สร้างไฟล์ <code>package.json</code></h3>
<p>ไฟล์นี้บอกว่า app ชื่ออะไร ใช้ dependencies อะไร และรันด้วยคำสั่งอะไร</p>
<pre><code class="language-bash">cat &gt; package.json &lt;&lt; 'EOF'
{
  "name": "docker-app",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
EOF
</code></pre>
<blockquote>
<p><code>"start": "node app.js"</code> คือคำสั่งที่จะรันตอนพิมพ์ <code>npm start</code></p>
</blockquote>
<h3>3.4 ตรวจสอบไฟล์ที่สร้าง</h3>
<pre><code class="language-bash">ls -la
</code></pre>
<p>ควรเห็น <code>app.js</code> และ <code>package.json</code></p>
<hr>
<h2>Step 4: Create Dockerfile</h2>
<p>Dockerfile คือไฟล์ที่บอก Docker ว่าจะ build image ยังไง</p>
<pre><code class="language-bash">cat &gt; Dockerfile &lt;&lt; 'EOF'

#a. ใช้ Node.js official image เป็น base image
FROM node:18

#b. กำหนด working directory เป็น /app
WORKDIR /app

#c. Copy source code ทั้งหมดเข้าไปใน /app
COPY . .

#d. ติดตั้ง dependencies
RUN npm install

#e. เปิด port 3000
EXPOSE 3000

#f. คำสั่ง default สำหรับรัน app
CMD ["npm", "start"]
EOF
</code></pre>
<h3>อธิบายแต่ละ Instruction</h3>

Instruction | ความหมาย
-- | --
FROM node:18 | ใช้ Node.js version 18 เป็น base image
WORKDIR /app | กำหนดให้ทำงานใน directory /app
COPY . . | Copy ไฟล์ทั้งหมดในโฟลเดอร์ปัจจุบันเข้าไปใน /app
RUN npm install | ติดตั้ง dependencies ตาม package.json
EXPOSE 3000 | บอกว่า container ใช้ port 3000
CMD ["npm", "start"] | คำสั่งที่รันตอน container เริ่มทำงาน

### Project Structure
```
docker-app/
├── Dockerfile
├── package.json
└── app.js
```
 
---
 
## Step 5: Build Docker Image
 
### 5.1 Build image
```bash
docker build -t myapp:v1 .
```
 
### อธิบายคำสั่ง
| ส่วน | ความหมาย |
|------|-----------|
| `docker build` | คำสั่ง build image |
| `-t myapp:v1` | ตั้งชื่อ (tag) image ว่า `myapp:v1` |
| `.` | ใช้ Dockerfile ใน directory ปัจจุบัน |
 
### 5.2 ตรวจสอบ image ที่ build แล้ว
```bash
docker images
```
 
ควรเห็น output แบบนี้:
```
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
myapp        v1        xxxxxxxxxxxx   X seconds ago   XXX MB
```
 
---
 
## Step 6: Run and Test
 
### 6.1 รัน container
```bash
docker run -p 3000:3000 myapp:v1
```
 
### อธิบายคำสั่ง
| ส่วน | ความหมาย |
|------|-----------|
| `docker run` | สั่งให้ Docker รัน container |
| `-p 3000:3000` | เชื่อม port 3000 ของเครื่องเราเข้ากับ port 3000 ใน container |
| `myapp:v1` | ชื่อ image ที่จะรัน |
 
> **`-p [port เครื่องเรา]:[port ใน container]`**
> ถ้าไม่ใส่ `-p` จะเข้าถึง app จาก browser ไม่ได้
 
### 6.2 ทดสอบ
เปิด Browser แล้วไปที่:
```
http://localhost:3000
```
ควรเห็น: **Hello from Docker!**
 
### 6.3 คำสั่งเพิ่มเติม
```bash
# ดู container ที่กำลังรันอยู่
docker ps
 
# หยุด container (เอา container_id จาก docker ps)
docker stop <container_id>
 
# รันแบบ background (detached mode)
docker run -d -p 3000:3000 myapp:v1
```
 
---
 
## Command Summary
 
| Command | Description |
|---------|-------------|
| `docker build -t myapp:v1 .` | Build image ชื่อ `myapp:v1` |
| `docker images` | ดู image ทั้งหมด |
| `docker run -p 3000:3000 myapp:v1` | รัน container และเปิด port 3000 |
| `docker run -d -p 3000:3000 myapp:v1` | รัน container แบบ background |
| `docker ps` | ดู container ที่กำลังรันอยู่ |
| `docker stop <container_id>` | หยุด container |
| `docker rm <container_id>` | ลบ container |
| `docker rmi myapp:v1` | ลบ image |


</body></html><!--EndFragment-->
</body>
</html>