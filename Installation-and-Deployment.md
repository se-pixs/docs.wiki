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