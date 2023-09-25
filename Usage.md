*Now that you're done with the tedious setup and installation process, it's time to make yourself a cup of coffee*☕ *because you just achieved what few only dream about.*

## GNU/Linux
If you installed the program with the `install.sh` script, then you can just run the following command to see available options and some basic usage examples:
> Remember, you still have to run `tor2tor` as root or in a root shell. Failure to do that will result in the `tor` service not getting started.
```
tor2tor --help
``` 
```
Basic Usage
===========
    tor2tor http://example.onion


Other Examples
==============
    Run with headless WebDriver instances
    -------------------------------------
    tor2tor http://example.onion --headless
            
            
    Open each screenshot on capture
    -------------------------------
    tor2tor https://example.onion --open


tor2tor - by Richard Mwewa | https://about.me/rly0nheart

positional arguments:
  onion                 onion url to scrape

options:
  -h, --help            show this help message and exit
  --headless            run firefox in headless mode
  -l LIMIT, --limit LIMIT
                        number of links to capture
  -o, --open            open screenshot after capture
  -ps POOL_SIZE, --pool-size POOL_SIZE
                        size of the Firefox WebDriver instance pool (default: 3)
  -w WORKERS, --workers WORKERS
                        number of worker threads to run (default: 3)
  -d, --debug           run program in debug mode
  -v, --version         show program's version number and exit

Capture screenshots of onion services on an onion service.
```
## Windows
> Assuming you actually dared to pull the docker image

You can call `tor2tor` with the `docker run` command:
```
docker run tor2tor --help
```
calling tor2tor with an onion url should look like this:
```
docker run --tty --volume $PWD/tor2tor:/root/tor2tor tor2tor http://example.onion
```
> --tty Allocates a pseudo-TTY, use it to enable the container to display colours on output
>> --volume $PWD/tor2tor:/root/tor2tor Will mount the tor2tor directory from the container to your host machine.

## Note
> Captured screenshots will be saved in directories `C:\\Users\username\tor2tor\example.onion` (on Windows) or `/home/username/tor2tor/example.onion` (on GNU/Linux)
