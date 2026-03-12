<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker Lab - Task 1</h1>
<h2>Objective</h2>
<p>Create a simple Dockerfile and build an image using a Node.js application.</p>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Oracle VirtualBox installed</li>
<li>Ubuntu Desktop 24.04 LTS ISO</li>
</ul>
<hr>
<h2>Step 1: Create VM in VirtualBox</h2>
<ol>
<li>Open VirtualBox → Click <strong>New</strong></li>
<li>Set the following:
<ul>
<li>Name: <code>ubuntu-docker</code></li>
<li>Type: <code>Linux</code></li>
<li>Version: <code>Ubuntu 64-bit</code></li>
</ul>
</li>
<li>RAM: <code>4096 MB</code></li>
<li>Disk: <code>25 GB</code></li>
<li>Attach Ubuntu Desktop ISO → <strong>Start</strong></li>
<li>Install Ubuntu (set username/password that you can remember)</li>
</ol>
<hr>
<h2>Step 2: Install Docker</h2>
<p>Open Terminal in Ubuntu and run the following commands:</p>
<pre><code class="language-bash">sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
newgrp docker
docker --version
</code></pre>
<hr>
<h2>Step 3: Create Node.js App</h2>
<pre><code class="language-bash">mkdir docker-app &amp;&amp; cd docker-app
</code></pre>
<p>Create <code>app.js</code>:</p>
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
<p>Create <code>package.json</code>:</p>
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
<hr>
<h2>Step 4: Create Dockerfile</h2>
<pre><code class="language-bash">cat &gt; Dockerfile &lt;&lt; 'EOF'
# a. Use official Node.js image as base image
FROM node:18

# b. Set working directory to /app
WORKDIR /app

# c. Copy source code into /app
COPY . .

# d. Install dependencies
RUN npm install

# e. Expose port 3000
EXPOSE 3000

# f. Set default command to run the app
CMD ["npm", "start"]
EOF
</code></pre>
<h3>Project Structure</h3>
<pre><code>docker-app/
├── Dockerfile
├── package.json
└── app.js
</code></pre>
<hr>
<h2>Step 5: Build Docker Image</h2>
<pre><code class="language-bash">docker build -t myapp:v1 .
</code></pre>
<p>Verify the image was created:</p>
<pre><code class="language-bash">docker images
</code></pre>
<hr>
<h2>Step 6: Run and Test</h2>
<pre><code class="language-bash">docker run -p 3000:3000 myapp:v1
</code></pre>
<p>Open browser and go to:</p>
<pre><code>http://localhost:3000
</code></pre>
<p>You should see: <strong>Hello from Docker!</strong> 🐳</p>
<hr>
<h2>Command Summary</h2>

Command | Description
-- | --
docker build -t myapp:v1 . | Build image with tag myapp:v1
docker images | List all Docker images
docker run -p 3000:3000 myapp:v1 | Run container and expose port 3000
docker ps | List running containers
docker stop <container_id> | Stop a running container

</body></html><!--EndFragment-->
</body>
</html>