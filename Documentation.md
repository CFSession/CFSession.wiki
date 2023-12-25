# What is CFSession

CFSession is an extension of [requests](https://github.com/psf/requests) that utilizes [undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) to try and bypass IUAM cloudflare gateway so you can scrape the website just as how you would with requests.

**This wiki is valid for CFSesson V1.5 and up**

# Basic usage
Initialize the `.cfSession()` to create a session
```py
import CFSession

if __name__ == "__main__": 
    session = CFSession.cfSession()
    res = session.get("https://nowsecure.nl") #A Cloudflare protected site
    print(res.content)
```

You can also use a context manager so the session closes automatically if not used
```py
if __name__ == "__main__": 
    #Context Manager
    with CFSession.cfSession() as session:
        res = session.get("https://nowsecure.nl")
        print(res.content)
```

**Note: During the CFBypass process, you do not have to touch anything. The program will automatically do its own thing based on timing**



----
headless mode can be enabled for the chromedriver but it might have lower bypass success rate. 
```py
session = CFSession.cfSession(headless_mode=True)
```
----
If this method is seemingly stuck or not working
[Check here for an alternative](#running-on-a-headless-environment)

## Requests Session inside cfSession
You can also use the original `requests.Session()` inside `CFSession.cfSession()`
```py
import CFSession
cf_session_instance = CFSession.cfSession()
requests_session_instance = cf_session_instance.session
```
as of CFSession v1.3, cfSession will treat http error code 503 and 405 as cloudflare blocks and might falsely run the bypass process if it detects these codes. 

If you are expecting these errors then it might make sense to use this method

# Advanced usage
## cfDirectory 
`cfDirectory` is used to modify the directory of the cookies during the bypass process.
```py
from CFSession import cfDirectory, cfSession

# this saves cookies on CurrentDirectory/cacheDirectoryName
directory = cfDirectory(cache_path="cacheDirectoryName")
session = cfSession(directory=directory)
```

You can also rename the useragent and the session cookie
```py
from CFSession import cfDirectory, cfSession

directory = cfDirectory(cache_path="cacheDirectoryName", session_name=("cookie_filename.json", "useragent_filename.json"))
session = cfSession(directory=directory)
```

You can use `cfDirectory` to define your own chromedriver
```py
from CFSession import cfDirectory, cfSession

directory = cfDirectory(chromedriver_path="chromedriver.exe")
session = cfSession(directory=directory)
```

## Options
You can create an `Options()` instance to modify the behaviour of CFSession

```py
options = Options(
        proxy: dict = {},
        headless: bool = False,
        ignore_defaults: bool = False,
        chrome_options: uc.ChromeOptions = None,
        desired_capabilities: DesiredCapabilities = None,
)
session = cfSession(options=options)
```

`ChromeOptions` can be modified according to your own setting

```py
from CFSession import Options, cfSession
import undetected_chromedriver as uc

options = Options()
options.chrome_options = uc.ChromeOptions()
options.chrome_options.add_argument(f"--user-data-dir={...}") #Example argument
session = cfSession(options=options)
```

## Proxies
The `Proxy()` class was added in `CFSession V1.5` to streamline and simplify the process of applying proxies across two distinct libraries (requests and selenium) which cfSession is using. This addition was made to make proxy implementation more intuitive and simplier.

### Install SeleniumWire Certificate

CFSession utilizes `SeleniumWire` in order to gain seemless proxy configuration. 
However this convenience comes at a cost of Certificate errors due to `SeleniumWire` using its own certicate. <br> To fix this we simply need to install SeleniumWire's own certificate to reduce errors while using Proxies.


<font size='5'>First extract the certificate</font>

**CFToolkit method:**
```py
from CFSession import cftoolkit
cftoolkit.extract_swire_certificate()
```

**SeleniumWire method:**
```
python3 -m seleniumwire extractcert
```
<font size='5'>After extraction then install the certificate which is located at your current working directory</font>

**Ubuntu/Debian:**
> Follow [this guide](https://ubuntu.com/server/docs/security-trust-store)

**Windows:**
> Double click the certfile and click `install certificate`

**I dont want to:**

> If you do not want to install the `SeleniumWire` certificate then simply do:
```py
from CFSession import Options
options = Options(
    ignore_cert_errors = True
)
```
> Note: Some AV has firewalls that blocks unknown or untrustworthy certificates and requires you to manually install them on to your respective firewall/antivirus.


### Proxy Configuration
**Format: `{'{Scheme/Host Target}': '{proxyProtocol}://{username}:{password}@{hostname}:{PORT}'}`**
```py
Proxy(
    proxy: dict = None,
    proxy_hostname: str = None,
    proxy_scheme: str = None
    proxy_port : int = None,
    username: str = None,
    password: str = None,
    host: str = ['https','http'],
    resolve_by_proxy: bool = True
) -> CFSession.Proxy
```

**Basic Usage:** 
```py
from CFSession import Options, Proxy
proxy = Proxy({'https':'socks5://user:password@hostname.example:PORT'})
options = Options(proxy=proxy)
# OR
# options.proxy = proxy
```

> Note: `Proxy` is also compatible requests. 
> **e.g.**
```py
import requests
proxy = Proxy({'https':'socks5://user:password@hostname.example:PORT'})
requests.get(proxies=proxy)
```

> If the `proxy` dictionary is provided, it takes precedence over individual proxy details. If `proxy` is not provided, both `proxy_hostname` and `proxy_port` must be specified.
>
> You cannot use the `proxy` parameters and the `proxy_hostname`, `proxy_port` parameters simulatenously and will throw a `ProxyConfigurationError` if done otherwise.

### Explicit proxy configuration

If you want to set your proxy explicitly then you can also do it this way: 

```py
Proxy(
    proxy_hostname = '10.0.0.1',
    proxy_scheme = 'socks5'
    proxy_port = '1008',
    #Optional but fill if required
    username = 'user',
    passowrd = 'password',
    host = ['https','http']
)
```
- proxy_hostname (str): The hostname or IP address of the proxy.
- proxy_scheme (str): The scheme of your proxy
- proxy_port (int): The port number of the proxy.
- username (str): The username for proxy authentication.
- password (str): The password for proxy authentication.
- host (str, optional): The protocol or host target for the proxy (e.g., 'http', 'https')

Set your `host` to give proxy for a specific scheme and or host

**e.g.**
```py
Proxy(
    proxy_hostname = '10.0.0.1',
    proxy_scheme = 'socks5',
    proxy_port = '1008',
    #Optional but fill if required
    username = 'user',
    passowrd = 'password',
    host = 'https://10.1.10.2'
)
```
This behavior is similar to [requests](https://requests.readthedocs.io/en/latest/user/advanced.html?proxies:~:text=To%20give%20a%20proxy%20for%20a%20specific%20scheme%20and%20host%2C%20use%20the%20scheme%3A//hostname%20form%20for%20the%20key.%20This%20will%20match%20for%20any%20request%20to%20the%20given%20scheme%20and%20exact%20hostname.#:~:text=To%20give%20a%20proxy%20for%20a%20specific%20scheme%20and%20host%2C%20use%20the%20scheme%3A//hostname%20form%20for%20the%20key.%20This%20will%20match%20for%20any%20request%20to%20the%20given%20scheme%20and%20exact%20hostname.) and is also supported by [SeleniumWire](https://github.com/wkeeling/selenium-wire?tab=readme-ov-file#proxies)


### Additional proxy configuration
```py
Proxy(
    resolve_by_proxy: bool = True
)
```

`resolve_by_proxy` is an argument that allows whether DNS resolution is to happen by the client or by proxy when using `socks5` scheme.

If `True`, it replaces your scheme to `socks5h` when using the `socks5` protocol.

You can test your proxy configuration by calling the `.test_proxy()` method on the Proxy instance

## cfSimulacrum
This is a special instance of `cfSession` where you are able to customize the internal workings of `CFSession`.
You are able to set your own functionality and directly access to Selenium drivers.

```py
from CFSession import cfSimulacrum

if __name__ == "__main__": #This line is still needed for windows on libraries still using undetected-chromedriver<=3.1.3
    simSession = cfSimulacrum()
    simSession.copen("https://www.youtube.com/watch?v=fgkgL8Z6z-c") #this function returns CFSession.cf.SiteBrowserProcess
    simSession.find() #this function returns CFSession.cf.CFBypass
    simSession.search(target_title=["NOMA - Brain Power - YouTube"]) #The browser will stay open if the title remains unchanged
```
### .copen()
```py
.copen(url, *args, **kwargs)
``` 
initializes `CFSession.cf.SiteBrowserProcess`
and opens the url provided.

### .find()
```py
.find()
```
Initializes  `CFSession.cf.CFBypass`

### .search()
```py
.search(target_title: str | list)
```
What this does is search for the webpage's title and will keep it open if it is always matching.  If the title has changed and no longer matching then it will close the browser and automatically collect the session cookies.

# Running on a Headless environment
If `headless_mode` does not work, or fails to bypass, you can use `xvfb` to run the python script under a headless virtual desktop

## Install xvfb
```
sudo apt update
sudo apt install xvfb
```

## Run the script
assume your python script is named `myScraper.py`
```py
#myScraper.py
import CFSession

if __name__ == "__main__": 
    session = CFSession.cfSession()
    res = session.get("https://nowsecure.nl") #A Cloudflare protected site
    print(res.content)
```

then just simply run it as 
```
xvfb-run python3 myScraper.py
```
And the python script will work just as how it would if ran in a desktop environment.

# Developer Tools

## Debug Mode
If you want to view the logs you can do:
```py
from CFSession import cfSession
from CFSession import cf

cf.DEBUG = True #Enable debug mode

if __name__ == "__main__": 
    with cfSession() as session:
        res = session.get("https://nowsecure.nl")
        print(res.content)
```
