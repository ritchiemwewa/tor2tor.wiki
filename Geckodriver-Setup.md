# GNU/Linux
**1.** Go to the geckodriver [releases page](https://github.com/mozilla/geckodriver/releases/). Find the latest version of the driver for your platform and download it

**2.** Extract the downloaded file
```
tar -xvzf geckodriver*
```

**3.** Make it executable
```
chmod +x geckodriver
```

**4.** Add geckodriver to your system path
```
export PATH=$PATH:/path/to/downloaded/geckodriver
```

## Note
> If you encounter issues with the above commands, then you should run them as root (with `sudo`)


# Windows
**1.** Go to the geckodriver [releases page](https://github.com/mozilla/geckodriver/releases/). Find the geckodriver.exe binary for your platform and download it

**2.** Move the downloaded executable to *C:\Users\yourusername\AppData\Local\Programs\Python\Python311*

## Note
> The numbers on the directory 'Python310' will depend on the version of Python you have
