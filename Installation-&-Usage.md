## Install from GitHub
```
pip install git+https://github.com/rly0nheart/tor2tor.git
```

## Pull Docker Image from DockerHub
```
docker pull rly0nheart/tor2tor:master
```

# Usage
```
Basic Usage
===========
    tor2tor --url https://example.onion


Other Examples
==============
    Configure the tor.exe binary (for Windows systems)
    --------------------------------------------------
    tor2tor --tor C:\\path\\to\\tor.exe


    Run with headless Firefox
    -------------------------
    tor2tor --headless --url https://example.onion
            
            
    Open each image on capture
    --------------------------
    tor2tor --open --url https://example.onion
```
## Windows
Once installed, you will need to feed the path of the tor.exe binary to the program.

Navigate to the directory of the Tor bundle that you extracted and find `tor.exe` right-click on it and then click `Copy as Path` in the context menu.

After that's done, call tor2tor with the `-t/--tor` argument and pass the tor.exe path to the argument:
```
tor2tor --tor C:\path\to\tor.exe
```

### Note
> This will write the tor binary path to the program's data.json file.
>> This command is a once off.


To start scraping, just call tor2tor again and pass the target onion url to the `-u/--url` argument:
```
tor2tor --url http://example.onion
```

## GNU/Linux

### Note
> You will not need to call tor2tor with the `-t/--tor` argument on first run.


This assumes you already installed the tor package as previously mentioned in `Installation`, you can proceed to call tor2tor with `-u/--url` and pass the desired onion url:
```
tor2tor --url http://example.onion
```

## Docker Image
```
docker run -v $PWD/tor2tor:/root/tor2tor rly0nheart/tor2tor:master --url http://example.onion
```

### Note
> `-v $PWD/tor2tor:/root/tor2tor` will mount the container's tor2tor directory to the local system.


Captured screenshots will be saved in directories `C:\\Users\username\tor2tor\example.onion` (on Windows) or `/home/user/tor2tor/example.onion` (on GNU/Linux)
