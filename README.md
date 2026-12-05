[![Version](https://img.shields.io/npm/v/website-scraper-puppeteer.svg?style=flat)](https://www.npmjs.org/package/website-scraper-puppeteer)
[![Downloads](https://img.shields.io/npm/dm/website-scraper-puppeteer.svg?style=flat)](https://www.npmjs.org/package/website-scraper-puppeteer)
[![Node.js CI](https://github.com/website-scraper/website-scraper-puppeteer/actions/workflows/node.js.yml/badge.svg)](https://github.com/website-scraper/website-scraper-puppeteer)
[![Code Coverage](https://qlty.sh/gh/website-scraper/projects/website-scraper-puppeteer/coverage.svg)](https://qlty.sh/gh/website-scraper/projects/website-scraper-puppeteer)

# website-scraper-puppeteer
Plugin for [website-scraper](https://github.com/website-scraper/node-website-scraper) which returns html for dynamic websites using [puppeteer](https://github.com/puppeteer/puppeteer).

## Sponsorship

Maintenance of this project is made possible by all the [contributors](https://github.com/website-scraper/node-website-scraper/graphs/contributors) and [sponsors](https://github.com/sponsors/s0ph1e). If you'd like to sponsor this project and have your logo appear below click [here](https://github.com/sponsors/s0ph1e) 💖

### Platinum sponsors

<table>
    <tr>
        <td width="268">
            <a href="https://byteful.com/?utm_source=github&utm_medium=github-sponsor&utm_campaign=scraper_github_sponsorship" target="_blank" title="Ethically sourced residential proxy infrastructure powering web scraping and AI agents">
                <img src="https://raw.githubusercontent.com/website-scraper/website-scraper-puppeteer/master/images/sponsors/byteful.svg">
            </a>
        </td>
        <td>
            <a href="https://byteful.com/?utm_source=github&utm_medium=github-sponsor&utm_campaign=scraper_github_sponsorship" target="_blank">Byteful</a> supplies ethical residential, mobile, ISP, and datacenter proxies, plus scraping and AI automation tools. Use code PUPPETSCRAPER10: 10% off residential proxies.
        </td>
    </tr>
    <tr>
        <td width="268">
            <a href="https://www.rapidproxy.io/?ref=scrap" target="_blank" title="RapidProxy — Reliable Proxies for Web Scraping">
                <img src="https://raw.githubusercontent.com/website-scraper/website-scraper-puppeteer/master/images/sponsors/rapidproxy.png" height="100px">
            </a>
        </td>
        <td>
            Power your website scraping projects with <a href="https://www.rapidproxy.io/?ref=scrap" target="_blank">RapidProxy's</a> 90M+ residential IPs across 195+ countries. Traffic never expires.
            Get 10% OFF with code RAPID10.
        </td>
    </tr>
</table>

### Sponsors

<!-- sponsors --><a href="https://github.com/aivus"><img src="https:&#x2F;&#x2F;github.com&#x2F;aivus.png" width="60px" alt="User avatar: Illia Antypenko" /></a><a href="https://github.com/swissspidy"><img src="https:&#x2F;&#x2F;github.com&#x2F;swissspidy.png" width="60px" alt="User avatar: Pascal Birchler" /></a><a href="https://github.com/itscarlosrufo"><img src="https:&#x2F;&#x2F;github.com&#x2F;itscarlosrufo.png" width="60px" alt="User avatar: Carlos Rufo" /></a><a href="https://github.com/francescamarano"><img src="https:&#x2F;&#x2F;github.com&#x2F;francescamarano.png" width="60px" alt="User avatar: Francesca Marano" /></a><a href="https://github.com/github"><img src="https:&#x2F;&#x2F;github.com&#x2F;github.png" width="60px" alt="User avatar: GitHub" /></a><a href="https://github.com/Belrestro"><img src="https:&#x2F;&#x2F;github.com&#x2F;Belrestro.png" width="60px" alt="User avatar: Andrew Vorobiov" /></a><a href="https://github.com/Effiezhu"><img src="https:&#x2F;&#x2F;github.com&#x2F;Effiezhu.png" width="60px" alt="User avatar: " /></a><a href="https://github.com/madebyyusuf"><img src="https:&#x2F;&#x2F;github.com&#x2F;madebyyusuf.png" width="60px" alt="User avatar: Yusuf" /></a><a href="https://github.com/Alex-Byteful"><img src="https:&#x2F;&#x2F;github.com&#x2F;Alex-Byteful.png" width="60px" alt="User avatar: Alex-Byteful" /></a><a href="https://github.com/Proxy-Network-RS"><img src="https:&#x2F;&#x2F;github.com&#x2F;Proxy-Network-RS.png" width="60px" alt="User avatar: Mescent Network Inc" /></a><!-- sponsors -->

## Requirements
* nodejs version >= 20
* website-scraper version >= 6

## Installation
```sh
npm install website-scraper website-scraper-puppeteer
```

### Installing Chrome

Puppeteer normally downloads a compatible version of Chrome automatically during installation via a `postinstall` script. Starting with **npm v12**, lifecycle scripts (including `postinstall`) are disabled by default, so this automatic download no longer runs. You may then see an error like `Could not find Chrome (ver. ...)` when scraping.

If you use **npm v12 or newer** (or another package manager that blocks install scripts, e.g. recent `pnpm`), install Chrome manually after installing the packages:

```sh
npx puppeteer browsers install chrome
```

Alternatives:
* Re-enable install scripts by adding `puppeteer` to the [`allowScripts`](https://docs.npmjs.com/cli/v12/using-npm/config#allow-scripts) field in your `package.json` (or `.npmrc`), so the browser is downloaded automatically again.
* Use a Chrome/Chromium already installed on your system by pointing Puppeteer to it via `launchOptions.executablePath` (or the `PUPPETEER_EXECUTABLE_PATH` environment variable).

See Puppeteer's guide on [why automatic downloads can be blocked](https://pptr.dev/guides/installation#automatic-downloads-can-be-blocked) for more details.

## Usage
```javascript
import scrape from 'website-scraper';
import PuppeteerPlugin from 'website-scraper-puppeteer';

await scrape({
    urls: ['https://www.instagram.com/gopro/'],
    directory: '/path/to/save',
    plugins: [ 
      new PuppeteerPlugin({
        launchOptions: { headless: true }, /* optional */
        gotoOptions: { waitUntil: "networkidle0" }, /* optional */
        scrollToBottom: { timeout: 10000, viewportN: 10 }, /* optional */
        exclusiveRendering: true, /* optional */
      })
    ]
});
```
Puppeteer plugin constructor accepts the following params:
* `launchOptions` - *(optional)* - puppeteer launch options, can be found in [puppeteer docs](https://pptr.dev/api/puppeteer.launchoptions)
* `gotoOptions` - *(optional)* - puppeteer page.goto options, can be found in [puppeteer docs](https://pptr.dev/api/puppeteer.gotooptions)
* `scrollToBottom` - *(optional)* - in some cases, the page needs to be scrolled down to render its assets (lazyloading). Because some pages can be really endless, the scrolldown process can be interrupted before reaching the bottom when one or both of the limitations below are reached:
    * `timeout` - in milliseconds
    * `viewportN` - viewport height multiplier
* `exclusiveRendering` - *(optional, default `true`)* - render pages one at a time and never while other requests are in flight, so cookies rotated by a page (see [Cookies](#cookies)) are never presented stale. Set to `false` for websites which don't rotate cookies: pages are then rendered concurrently, which is considerably faster on large websites.

## Cookies
Cookies passed in `request.headers.Cookie` (website-scraper option) are set into the browser's cookie jar for the scraped urls' hosts (including their subdomains), so pages opened in puppeteer send them too — but they are not leaked to other domains.
This also applies when a scraped url redirects to a different host (e.g. `example.com` → `shop.example.net`): the redirect target does not receive the configured cookies unless its host is listed in `urls`.
The jar is the source of truth afterwards: if the website rotates or refreshes cookies (via `Set-Cookie`, including on redirects, or js executed on the page), the updated cookies are used for all subsequent requests.
To keep rotated cookies consistent, pages are rendered one at a time and never while other requests are in flight, regardless of `requestConcurrency` (see the `exclusiveRendering` option to disable this).

```javascript
await scrape({
    urls: ['https://example.com/'],
    directory: '/path/to/save',
    request: {
        headers: { Cookie: 'session=abc123' }
    },
    plugins: [ new PuppeteerPlugin() ]
});
```

## How it works
It starts Chromium in headless mode which just opens page and waits until page is loaded.
It is far from ideal because probably you need to wait until some resource is loaded or click some button or log in. Currently this module doesn't support such functionality.
