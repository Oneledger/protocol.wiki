## Setup

  - [Ubuntu](#ubuntu)
    - [Install Docker](#install-docker)
    - [Install Docker Compose](#install-docker-compose)
    - [Install Python Dependencies](#install-python-dependencies)
    - [Clone Protocol Source Code](#clone-protocol-source-code)
    - [Build Docker Image](#build-docker-image)
  - [MacOS](#macos)
    - [Install HomeBrew](#install-homebrew)
    - [Install Docker](#install-docker-1)
    - [Install Docker Compose](#install-docker-compose-1)
    - [Install Python Dependencies](#install-python-dependencies-1)
    - [Clone Protocol Source Code](#clone-protocol-source-code-1)
  - [Windows](#windows)
    - [Install Docker Desktop](#install-docker-desktop)
    - [Install Python Dependencies](#install-python-dependencies-2)
    - [Clone Protocol Source Code](#clone-protocol-source-code-2)

## Usage
- [Description](#description)
- [Commands](#commands)


### Ubuntu
#### Install Docker
1. Get convenience script from the official docker site and run it with sudo priveleges.
<pre><code>$ curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh</code></pre>

2. Add your user to the 'docker' group in order to run as non-root user.
<pre><code>$ sudo usermod -aG docker your-user</code></pre>

3. Log out and re-log in for the step above to take effect.

* Note: If you are having trouble with the above steps, please visit https://docs.docker.com/engine/install/ubuntu/ for alternative methods

#### Install Docker Compose
1. Upgrade apt sources.
<pre><code>$ sudo apt-get upgrade</code></pre>

2. Download Docker Compose v1.24.0 (You can install a newer version but the behaviour isn't  fully tested)
<pre><code>$ sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose</code></pre>

3. Change mode of the binary to executable.
<pre><code>$ sudo chmod +x /usr/local/bin/docker-compose</code></pre>

* Note: If you are having trouble installing docker-compose please refer to the official documentation: https://docs.docker.com/compose/install/

#### Install Python Dependencies
1. Install pip for python 2.7XX
<pre><code>$ sudo apt install python-pip</code></pre>
2. Install python yaml package
<pre><code>$ pip install pyyaml</code></pre>

#### Clone Protocol Source Code
1. Install git if you haven't already.
<pre><code>$ sudo apt install git</code></pre>
2. Create a new directory to store your source code.
<pre><code>$ mkdir ~/go</code></pre>
3. Clone Protocol repository.
<pre><code>$ git clone https://github.com/Oneledger/protocol.git</code></pre>
4. Create directories to map as your shared volumes and export as environment variables.
<pre><code>$ mkdir -p -- ~/oldata/docker ~/oldata/docker/bin
$ export DOCKERPATH=~/oldata/docker
$ export DOCKERBIN=~/oldata/docker/bin
$ export PROTOCOLPATH=~/go/protocol</code></pre>

#### Build Docker Image
1. Navigate to default folder in the protocol source code.
<pre><code>cd ~/go/protocol/DOCKER-network/default</code></pre>
2. Build docker image.
<pre><code>docker build -t olprotocol .</code></pre>

### MacOS
#### Install HomeBrew
> If HomeBrew is already installed, please skip this step

- Install using official script:

<pre><code>/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"</code></pre>
- Check result:
<pre><code>brew -v</code></pre>

Some version info should come out after this command.

#### Install Docker
> Here CASK is needed, we need to install desktop version to handle macOS's permission request. After installed, we can use the cli version comes with desktop version.
<pre><code>brew install cask docker</code></pre>

After this is done, open docker desktop from launchpad, it will take some time to start.

Once it shows docker is running, try:
<pre><code>docker ps</code></pre>
If there is no error, docker is installed and working fine.

#### Install Docker Compose
<pre><code>brew install docker-compose</code></pre>
After it's installed, try:
<pre><code>docker-compose -v</code></pre>

There should be some version info come out.

#### Install Python Dependencies
> macOS comes with python2
1. Install pip for python 2.7XX
<pre><code>sudo -H python -m ensurepip</code></pre>
2. Install python yaml package
<pre><code>$ pip install pyyaml</code></pre>

#### Clone Protocol Source Code
- Install git if you haven't already.
<pre><code>brew install git</code></pre>

And follow the rest part in Ubuntu section: [Clone Protocol Source Code](#clone-protocol-source-code)


### Windows
#### Install Docker Desktop
1. Visit Docker's official website to download Docker Desktop: https://docs.docker.com/docker-for-windows/install/ (Keep in mind you will need a specific version of Windows 10 or higher)
2. Once you have followed all the installation steps, you will be prompted to restart.
3. After you have resarted, the docker deamon will attempt to start, then will prompt you to upgrade WSL2(Windows Subsystem for Linux). Follow the link provided and follow the steps.
4. Once WSL2 has been updated, the docker daemon will start.


#### Install Python Dependencies
1. Install python 2.7 for Windows: https://www.python.org/download/releases/2.7/
2. Install python module pyyaml
    - pip for python 2.7 doesn't seem to be supported for Windows 10 so you will have to get the module from: https://pyyaml.org/wiki/PyYAML
    - use 7zip to unpack the tar file and run the setup instructions specified by PyYAML (http://pyyaml.org/download/pyyaml/PyYAML-5.3.1.tar.gz)
3. Note - In powershell the default command is <code>py</code>, if you have other versions of python installed on your machine use the command <code>py -2</code> to specify python 2.7


#### Clone Protocol Source Code
1. Install Git for Windows: https://git-scm.com/download/win
    - If you are going to use the portable version remember to add the git binary path to your <code>PATH</code> environment variable.
2. Follow the instructions from Ubuntu section: [Clone Protocol Source Code](#clone-protocol-source-code) (Remember to create appropriate directories and environment variables in Windows)


### Description
In order to use the Oneledger docker network you will have to use the python command line interface application located in the protocol repository:

.../protocol/DOCKER-network/dockernet

This application allows a developer to build and run a local blockchain network with custom specifications.

General expected flow of commands:
1. Initialize docker compose files (init)
2. Start Network (start)
3. Rebuild binaries an restart network (update) - Can be done multiple times
4. Stop and remove containers and networks (stop)

<pre><code>
usage: dockernet [-h] {init,start,update,stop,run} ...

positional arguments:
  {init,start,update,stop,run}
                        sub-command help
    init                generate docker compose files
    start               start network with generated docker compose files
    update              stop containers, rebuild binaries and start back up
    stop                stop and remove all containers and networks
    run                 run command inside container

optional arguments:
  -h, --help            show this help message and exit
</code></pre>

### Commands
1. Initialize - init
<pre><code>
usage: dockernet init [-h] [--validators VALIDATORS]
                      [--nonvalidators NONVALIDATORS] [--loglevel LOGLEVEL]
                      [--total_funds TOTAL_FUNDS]
                      [--maturity_time MATURITY_TIME]
                      [--deleg_rewards_maturity_time DELEG_REWARDS_MATURITY_TIME]
                      [--rewards_interval REWARDS_INTERVAL]
                      [--funding_deadline FUNDING_DEADLINE]
                      [--voting_deadline VOTING_DEADLINE]
                      [--timeout_commit TIMEOUT_COMMIT] [--docker]
                      [--subnet SUBNET] [--empty_blocks] [--eth_rpc ETH_RPC]
                      [--deploy_smart_contracts] [--eth_pk ETH_PK] [--default]
                      [--image IMAGE] [--protocol_path PROTOCOL_PATH]
                      [--docker_path DOCKER_PATH] [--docker_bin DOCKER_BIN]
optional arguments:
  -h, --help            show this help message and exit
  --validators VALIDATORS
                        number of validator nodes
  --nonvalidators NONVALIDATORS
                        number of non validator nodes
  --loglevel LOGLEVEL   level of logging for each node
  --total_funds TOTAL_FUNDS
                        initial funds for the network
  --maturity_time MATURITY_TIME
                        staking maturity time in blocks
  --deleg_rewards_maturity_time DELEG_REWARDS_MATURITY_TIME
                        delegation rewards maturity in blocks
  --rewards_interval REWARDS_INTERVAL
                        number of reward blocks stored in one record
  --funding_deadline FUNDING_DEADLINE
                        governance proposal funding deadline in blocks
  --voting_deadline VOTING_DEADLINE
                        governance proposal voting deadline in blocks
  --timeout_commit TIMEOUT_COMMIT
                        time between each block creation in (ms)
  --docker              docker flag used by olfullnode init
  --subnet SUBNET       subnet of all node IP addresses
  --empty_blocks        create empty blocks
  --eth_rpc ETH_RPC     smart contract url
  --deploy_smart_contracts
                        deploy ethereum smart contract
  --eth_pk ETH_PK       ethereum test private key
  --default             use default docker compose files
  --image IMAGE         name of docker image
  --protocol_path PROTOCOL_PATH
                        protocol source code path (env variable used if not specified)
  --docker_path DOCKER_PATH
                        docker shared volume for nodes (env variable used if not specified)
  --docker_bin DOCKER_BIN
                        path for protocol executables (env variable used if not specified)
</code></pre>

2. Start - start
<pre><code>
usage: dockernet start [-h] [--docker_path DOCKER_PATH]
                       [--docker_bin DOCKER_BIN] [--deploy_smart_contracts]
optional arguments:
  -h, --help            show this help message and exit
  --docker_path DOCKER_PATH
                        docker shared volume for nodes (env variable used if not specified)
  --docker_bin DOCKER_BIN
                        path for protocol executables (env variable used if not specified)
  --deploy_smart_contracts
                        wait for smart contract to be deployed before starting nodes
                        (argument is only necessary if it was specified in the init command)
</code></pre>

3. Update - update
<pre><code>
usage: dockernet update [-h] [--genesis]
optional arguments:
  -h, --help  show this help message and exit
  --genesis   clean node data and start from genesis stored in $DOCKERPATH
</code></pre>

4. Stop - stop
<pre><code>
usage: dockernet stop [-h] [--clean]
optional arguments:
  -h, --help  show this help message and exit
  --clean     clean node data
</code></pre>

5. Run - run
<pre><code>
usage: dockernet run [-h] container cmd
.
positional arguments:
  container   container to execute command in
  cmd         command to be executed in container
.
optional arguments:
  -h, --help  show this help message and exit
</code></pre>
