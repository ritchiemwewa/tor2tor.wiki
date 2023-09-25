*So now you want to uninstall `tor2tor` together its dependencies because you found out that aliens run the darkweb? Here's how you should go about it*

## GNU/Linux
Navigate to the `tor2tor` directory that you cloned and find `uninstall.sh` file.

Run it!
> Assuming you also made it executable with `chmod +x uninstall.sh`
```
./uninstall.sh
```
This will uninstall `tor`, delete the `geckodriver` binary and uninstall `tor2tor`

## Windows
> Assuming you somehow managed to install docker and pull the image because you didn't give up

You can stop (if it's running) and remove the container by running:
```
docker rm -f tor2tor
```