* Tor bundle (Windows)
* Tor package (GNU/Linux)
* Firefox Browser
* [Geckodriver](https://github.com/mozilla/geckodriver/releases)
```
Firefox, requires geckodriver, which needs to be installed before tor2tor can be run. Make sure it’s in your PATH, e. g., place it in /usr/bin or /usr/local/bin.

Failure to observe this step will give you an error selenium.common.exceptions.WebDriverException: Message: ‘geckodriver’ executable needs to be in PATH.

- Copied from Selenium PyPI :)
  ```
  
Before the initial installation, make sure you have the tor package/bundle. On GNU/Linux, it can be installed with `sudo apt install tor -y`. 
On Windows systems you will need to download the Tor Bundle from [here](https://www.torproject.org/download/tor/) and extract it.

*See [Geckodriver Setup](https://github.com/rly0nheart/tor2tor/wiki/Geckodriver-Setup) page for a step-by-step guide on setting up geckodriver .*

## Note
> Installation of the tor bundle/package won't be required for the docker image. 
