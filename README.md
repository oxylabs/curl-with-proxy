# How to Use cURL With Proxy

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Curl&color=brightgreen" />](https://github.com/topics/curl) [<img src="https://img.shields.io/static/v1?label=&message=Proxy&color=important" />](https://github.com/topics/proxy)

- [What is cURL?](#what-is-curl)
- [Installation](#installation)
- [What you need to connect to a proxy](#what-you-need-to-connect-to-a-proxy)
- [Command line argument to set proxy in cURL](#command-line-argument-to-set-proxy-in-curl)
- [Using environment variables](#using-environment-variables)
- [Configure cURL to always use a proxy](#configure-curl-to-always-use-a-proxy)
- [Ignore or override proxy for one request](#ignore-or-override-proxy-for-one-request)
- [Bonus tip – turning proxies off and on quickly](#bonus-tip--turning-proxies-off-and-on-quickly)
- [cURL socks proxy](#curl-socks-proxy)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

This step-by-step guide will explain how to use cURL or, simply, curl with proxy servers. It covers all the aspects, beginning from installation to explaining various options to set the proxy.

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877).

## What is cURL?

cURL is a command line tool for sending and receiving data using the URL. The following command gets the HTML of the page and prints it in the console:

```shell
curl https://www.google.com
```

## Installation

cURL is provided with many Linux distributions and MacOS. Now, it is also provided with Windows 10. You can check whether your computer has curl installed by opening your terminal and running the following command:

```shell
curl --version
```

## What you need to connect to a proxy

You’ll need the following information to anonymize curl behind a proxy:

- proxy server address
- port
- protocol
- username (if authentication is required)
- password (if authentication is required)

In this tutorial, let's assume that the proxy server is **127.0.0.1**, the port is **1234**, the user name is **user**, and the password is **pwd**. We will look into multiple examples covering various protocols.

## Command line argument to set proxy in cURL

Open the terminal, type the following command, and press Enter:

```shell
curl --help
```

The output is going to be a huge list of options. One of them is going to look like this:

```shell
-x, --proxy [protocol://]host[:port] 
```

Note that **x** is lowercase, and it is case-sensitive. The proxy details can be supplied using the **-x** or **–proxy** switch. Both mean the same thing:

```shell
curl -x "http://user:pwd@127.0.0.1:1234" "http://httpbin.org/ip"
```

or

```shell
curl --proxy "http://user:pwd@127.0.0.1:1234" "http://httpbin.org/ip"
```

**NOTE.** If there are SSL certificate errors, add **-k** (lowercase) to the **curl** command. This will allow insecure server connections when using SSL:

```shell
curl --proxy "http://user:pwd@127.0.0.1:1234" "http://httpbin.org/ip" -k
```

Another interesting thing to note here is that the default proxy protocol is HTTP. Thus, the following two commands will do exactly the same:

```shell
curl --proxy "http://user:pwd@127.0.0.1:1234" "http://httpbin.org/ip"
curl --proxy "user:pwd@127.0.0.1:1234" "http://httpbin.org/ip"
```

## Using environment variables

Another way to use proxy with curl is to set the environment variables **http_proxy** and **https_proxy**:

```shell
export http_proxy="http://user:pwd@127.0.0.1:1234"
export https_proxy="http://user:pwd@127.0.0.1:1234"
```

After running these two commands, run **curl** normally:

```shell
curl "http://httpbin.org/ip"
```

To stop using a proxy, turn off the global proxy by unsetting these two variables:

```shell
unset http_proxy
unset https_proxy
```

## Configure cURL to always use a proxy

If you want a proxy for curl but not for other programs, you can create a [curl config file](https://everything.curl.dev/cmdline/configfile.html).

For Linux and MacOS, open the terminal and navigate to your home directory. If there is already a **.curlrc** file, open it. If there is none, create a new file. Here are the set of commands that can be run:

```shell
cd ~
nano .curlrc
```

In this file, add a proxy authorization line:

```shell
proxy="http://user:pwd@127.0.0.1:1234"
```

Save the file. Now, curl with proxy is ready to be used. 

Simply run **curl** normally and it will read the proxy from **.curlrc** file.

```shell
curl "http://httpbin.org/ip"
```

On Windows, the file is named **_curlrc**. This file can be placed in the **%APPDATA%** directory.

To find the exact path of **%APPDATA%**, open the command prompt and run the following command:

```shell
echo %APPDATA%
```

This directory will be something like **C:\Users\<your_user>\AppData\Roaming**. Now go to this directory, create a new file **_curlrc**, and set the proxy by adding this line:

```shell
proxy="http://user:pwd@127.0.0.1:1234"
```

It works exactly the same way in Linux, MacOS, and Windows.

## Ignore or override proxy for one request

To override the proxy for one request, set the new proxy using the **-x** or **–proxy** switch as usual:

```shell
curl --proxy "http://user:pwd@1.0.0.1:8090" "http://httpbin.org/ip"
```

## Bonus tip – turning proxies off and on quickly

You can create an alias in your **.bashrc** file to set proxies and unset proxies. For example, open the **.bashrc** file using any editor and add these lines:

```shell
alias proxyon="export http_proxy=' http://user:pwd@127.0.0.1:1234';export https_proxy=' http://user:pwd@127.0.0.1:1234'"
alias proxyoff="unset http_proxy;unset https_proxy"
```

After adding the lines, save the **.bashrc** and update the shell to read this **.bashrc**. To do this, run this command in the terminal:

```shell
. ~/.bashrc
```

Now, you can quickly turn on the proxy, run one or more curl commands, and then turn off the proxies like this:

```shell
proxyon
curl "http://httpbin.org/ip"
curl "http://google.com"
proxyoff 
```

## cURL SOCKS proxy

If the proxy server is using the SOCKS protocol, the syntax remains the same:

```shell
curl -x "socks5://user:pwd@127.0.0.1:1234" "http://httpbin.org/ip"
```

If you want to learn more about using cURL with proxy, see our [blog post](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| One-off requests | A proxy set for a single command with `-x`, without touching any configuration |
| Shell-wide defaults | `http_proxy` and `https_proxy` environment variables, and what reads them |
| Permanent configuration | A `.curlrc` entry, so every curl command uses the proxy by default |
| Selective exceptions | Overriding or ignoring the proxy for one request when a default is set |
| Quick toggling | Shell functions that turn the proxy on and off between commands |
| SOCKS proxies | The same syntax against a SOCKS5 endpoint rather than HTTP |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What is the difference between `-x` and the `http_proxy` variable?

`-x` applies to that one command. `http_proxy` and `https_proxy` are read by curl — and by many other tools — for every command in that shell. Use the flag for a one-off, the variables for a session, and `.curlrc` for a permanent default.

### How do I send a username and password?

Either inside the proxy URL (`-x "http://user:pass@host:port"`) or with `-U user:pass`. The second keeps credentials out of your shell history if the URL is in a variable.

### Does `-x` work for HTTPS targets?

Yes. curl issues a `CONNECT` to the proxy and tunnels the TLS session through it, so the proxy forwards encrypted traffic without terminating it.

### How do I confirm the proxy is actually being used?

Request an address-echo endpoint such as `http://httpbin.org/ip` and compare the result with and without the proxy, as the examples below do. Add `-v` to see the connection curl makes.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877)
- [Proxies documentation](https://developers.oxylabs.io/products/proxies?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877)
- [How to use cURL with proxy](https://oxylabs.io/blog/curl-with-proxy?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877) — the full write-up of this tutorial
- [All proxy integrations](https://github.com/oxylabs/proxy-integrations) — the same guide for wget, Python, Node.js, Java and more
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=curl-with-proxy&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
