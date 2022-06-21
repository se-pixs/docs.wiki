# Installation
Our webapp is entirely containerized.
Therefore some prerequisites have to be satisfied.

Note: this application currently does not support Apple Silicon chips or Windows. It is meant to be installed on Linux servers.

## Prerequisites
### 1. Docker
If not already present you may want to consult the public installation guide [here.](https://docs.docker.com/get-docker/).
### 2. docker-compose
If not already present see [here](https://docs.docker.com/compose/install/) for installation instructions.

## Clone repositories
Clone both of our repos.
You can go with:
```shell
git clone https://github.com/se-pixs/frontend.git
git clone https://github.com/se-pixs/backend.git
````
## Customize configuration

### Backend
1. Navigate to the backend folder:
   ```shell
   cd backend
   ```
2. Edit:
   ```shell
   nano docker-compose.yml
   ````
   Add the LAN IP Address of your docker host to the allowed ALLOWED_HOSTS env variable. Values are separated by a ",".

2. Open:
   ```shell
   nano configurations/server-config.json
   ````
   Change the value of ALLOWED_ORIGIN in line 19 and 37 to:
   ```shell
   http://<LAN IP Address of your Dockerhost>:3000
   ```

### Frontend
1. Navigate to the frontend folder
   ```shell
   cd ../frontend
   ```
2. Run:
   ```shell
   rm .env.local
   echo "NEXT_PUBLIC_BACKEND_EXTERNAL_ADDRESS=http://<LAN IP Address of your Dockerhost>:8000" > .env.local
   ````

3. Quit nano and execute:
   ```shell
   mv pixs.config.template.js pixs.config.js
   ```

## Image build and execution
1. In the frontend folder run:
   ```shell
   docker build . -t frontend:latest

2. Then run:
   ```shell
   cd ../backend
   docker build . -t backend:latest
   ```

3. With the same directory still, execute:
   ```shell
   docker-compose up -d
   ```
You might wait approximately 30 seconds before accessing PiXS at
```shell
http://<LAN IP Address of your Dockerhost>:3000
```


# GitHub Runner setup for organization Pixs
## Download & Preparation
### Create seperate user
```shell
adduser github-runner
usermod -aG docker github-runner
newgrp docker
chmod -R o+w pixs/
cd /pixs
```
### Download runner files

```shell
$ mkdir actions-runner && cd actions-runner# Download the latest runner package
$ curl -o actions-runner-linux-x64-2.291.1.tar.gz -L https://github.com/actions/runner/releases/download/v2.291.1/actions-runner-linux-x64-2.291.1.tar.gz# Optional: Validate the hash
$ echo "1bde3f2baf514adda5f8cf2ce531edd2f6be52ed84b9b6733bf43006d36dcd4c  actions-runner-linux-x64-2.291.1.tar.gz" | shasum -a 256 -c# Extract the installer
$ tar xzf ./actions-runner-linux-x64-2.291.1.tar.gz
```

## Runner Configuration
Create the runner and start the configuration experience
```shell
./config.sh --labels ubuntu-latest,linux,x64,self-hosted --url https://github.com/se-pixs --token <token>
screen -S runner
./run.sh
```
Deattach screen session by pressing Ctrl + A + D.

Attach screen terminal 
```shell
screen -r runner
```

## yml File