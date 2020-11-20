# Docker Network

## Setup
- [Ubuntu](#ubuntu)
    * [Install Docker](#install-docker)
    * [Install Docker Compose](#install-docker-compose)
    * [Install Python Dependencies](#install-python-dependencies)
    * [Clone Protocol Source Code](#clone-protocol-sourcecode)
    * [Build Docker Image](#build-docker-image)

- [MacOS](#example2)
- [Windows](#third-example)

## Usage


### Ubuntu
#### Install Docker
**1. Get convenience script from the official docker site and run it with sudo priveleges.**
<pre><code>$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh</code></pre>

**2. Add your user to the 'docker' group in order to run as non-root user.**
<pre><code>$ sudo usermod -aG docker your-user</code></pre>

**3. Log out and re-log in for the step above to take effect.**

* Note: If you are having trouble with the above steps, please visit https://docs.docker.com/engine/install/ubuntu/ for alternative methods

#### Install Docker Compose
**1. Upgrade apt sources.**
<pre><code>$ sudo apt-get upgrade</code></pre>

**2. Download Docker Compose v1.24.0 (You can install a newer version but the behaviour isn't  fully tested)**
<pre><code>$ sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</code></pre>

**3. Change mode of the binary to executable.**
<pre><code>$ sudo chmod +x /usr/local/bin/docker-compose</code></pre>

* Note: If you are having trouble installing docker-compose please refer to the official documentation: https://docs.docker.com/compose/install/

#### Install Python Dependencies
**1. Install pip for python 2.7XX**
<pre><code>$ sudo apt install python-pip</code></pre>
**2. Install python yaml package**
<pre><code>$ pip install pyyaml</code></pre>

#### Clone Protocol Source Code
**1. Install git if you haven't already.**
<pre><code>$ sudo apt install git</code></pre>
**2. Create a new directory to store your source code.**
<pre><code>$ mkdir ~/go</code></pre>
**3. Clone Protocol repository.**
<pre><code>$ git clone https://github.com/Oneledger/protocol.git</code></pre>
**4. Create directories to map as your shared volumes.**
<pre><code>$ mkdir -p -- ~/oldata/docker ~/oldata/docker/bin</code></pre>

#### Build Docker Image
**1. Navigate to default folder in the protocol source code.**
<pre><code>cd ~/go/protocol/DOCKER-network/default</code></pre>
**2. Build docker image.**
<pre><code>docker build -t olprotocol .</code></pre>

### MacOS
<pre><code></code></pre>
### Windows

<pre><code></code></pre>
