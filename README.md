## Duck DNS:

DuckDNS is a free Dynamic DNS (DDNS) service. It gives you a memorable domain name (like `yourname.duckdns.org`) that automatically updates to point to your current public IP address. DuckDNS keeps your domain updated so it always points to the right IP.

Most home internet connections don’t have a fixed (static) IP address— it changes occasionally. When that happens, it’s hard to access things like:

- a home server
- a game server
- a website hosted at home


### Key features:
- Free
- Very simple to use
- Supports IPv4 and IPv6
- Works with scripts, routers, Raspberry Pi, PCs, servers
- No advanced DNS features (it’s intentionally minimal)


### Common uses:
- Accessing a home lab
- Running a small website
- Remote access to a PC or Raspberry Pi


### Basic setup: 
- Sign in (GitHub, Google, etc.)
- Choose a subdomain
- Install or run an updater (script or app)



---
---



## DuckDNS Windows updater: 

1. Create your DuckDNS domain:
    - Go to DuckDNS and sign in (Google/GitHub/etc.)
    - Add a subdomain, e.g. `myserver.duckdns.org`
    - Copy your token (you’ll need it)

![alt text](./assets/01.png)


2. Download the Windows updater:
    - Select your Operating Systems: `windows-c#`
    - Choose a domain: `myserver.duckdns.org`
    - For Windows C# - Visual Studio 2013: 
        - Download **XWolfOverride** has produced a **C# updater** from the site: https://github.com/XWolfOverride/DuckDNS  
        - Release: `DuckDNS.zip`
    - Put it in a folder like: `C:\duckdns` and upzipped it. 

 
3. Run it once (test): 
    - Double-click `DuckDNS.exe`
    - Enter:
        - Your domain name: `myserver`
        - Your DuckDNS token: paste your token here 
        - Interval: 1m 
    - Click `Ok` and `Update Now`

![alt text](./assets/02.png)


4. Verify: Open Command Prompt: `ping myserver.duckdns.org`





## DuckDNS Linux updater: 

1. Create the update script: 

```
mkdir -p ~/duckdns
cd ~/duckdns
```


_Syntax:_
```
echo url="https://www.duckdns.org/update?domains=YOUR_DOMAIN&token=YOUR_TOKEN&ip=" | curl -k -o ~/duckdns/duck.log -K -
```



```
vi duck.sh

echo url="https://www.duckdns.org/update?domains=myserver&token=xxxxxx-xxxxx-xxxxxx&ip=" | curl -k -o ~/duckdns/duck.log -K -
```


```
chmod +x duck.sh
```


```
./duck.sh
```



_Auto-update with cron:_
```
crontab -e

*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
```


2. Verify: `ping myserver.duckdns.org` 





### Ref:
- [duckdns.org](https://www.duckdns.org/)
- [github.com/XWolfOverride/DuckDNS](https://github.com/XWolfOverride/DuckDNS)



