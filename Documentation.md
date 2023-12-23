# What is CFSession

CFSession is an extension of [requests](https://github.com/psf/requests) that utilizes [undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) to try and bypass IUAM cloudflare gateway so you can scrape the website just as how you would with requests.

**This wiki is valid for CFSesson V1.3 and up**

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
