## Note
> This assumes the Firefox browser is installed on the user's machine.

## GNU/Linux
### Clone the repository
```
$ git clone https://github.com/rly0nheart/tor2tor
```
### Move to the tor2tor directory
```
$ cd tor2tor
```
#### Note
> From this point, make sure you've started running the commands as root or in a root shell.

### Run the installation script
> Assuming you've already made it executable with `chmod +x install.sh`

```
./install.sh
```
The installation script will install `tor` then download and setup the latest version of `geckodriver`, and install `tor2tor` together with its dependencies (because we're all too lazy to manually do it)


## Windows
For Windows users, you can just pull the docker image from [DockerHub](https://hub.docker.com/r/rly0nheart/tor2tor)
```
docker pull rly0nheart/tor2tor
```
> This assumes you have docker installed and running
