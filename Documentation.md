## What is CFSession

CFSession is an extension of [requests](https://github.com/psf/requests) that utilizes [undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) to try and bypass IUAM cloudflare gateway so you can scrape the website just as how you would with requests.

**This wiki is valid for CFSesson V1.3**

## Usage examples


### Basic usage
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
### Requests Session inside cfSession
You can also use the original `requests.Session()` inside `CFSession.cfSession()`
```py
import CFSession
cf_session_instance = CFSession.cfSession()
requests_session_instance = cf_session_instance.session
```
as of CFSession v1.3, cfSession will treat http error code 503 and 405 as cloudflare blocks and might falsely run the bypass process if it detects these codes. 

If you are expecting these errors then it might make sense to use this method

## Advanced usage
### cfDirectory 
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
