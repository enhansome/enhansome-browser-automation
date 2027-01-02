# Awesome Browser Automation with stars

A curated list of awesome browser automation tools and resources.

Browser automation is the act of executing actions automatically in a web browser for testing, [web scraping](https://en.wikipedia.org/wiki/Web_scraping) or to perform repetitive tasks faster. Specialized software is usually required to do this. This software may control an external browser or be a browser itself.

## Contents

* [Tools](#tools)
  * [AI](#ai)
  * [Related tools](#related-tools)
* [Articles](#articles)
* [Resources](#resources)

## Tools

* [Playwright](https://github.com/microsoft/playwright) ⭐ 104,162 | 🐛 41 | 🌐 TypeScript | 📅 2027-01-02 - Cross-browser web automation platform for Node.js.
  * [invisible-playwright](https://github.com/feder-cr/invisible_playwright) ⭐ 2,780 | 🐛 5 | 🌐 Python | 📅 2027-01-02 - Drop-in Playwright wrapper that launches a stealth-patched Firefox 150 binary instead of vanilla Firefox.
  * [Clearcote](https://github.com/clearcotelabs/clearcote-browser) ⭐ 341 | 🐛 9 | 🌐 Python | 📅 2027-01-01 - Drop-in Playwright and Puppeteer launcher for a stealth Chromium build with its fingerprint protection patched into the engine.
* [Puppeteer](https://github.com/GoogleChrome/puppeteer) ⭐ 96,030 | 🐛 236 | 🌐 TypeScript | 📅 2026-12-31 - High level API in Node.js to control Chrome.
  * [Puppeteer-Extra](https://github.com/berstend/puppeteer-extra/tree/master/packages/puppeteer-extra) ⭐ 7,425 | 🐛 277 | 🌐 JavaScript | 📅 2024-07-18 - Plugin support for Puppeteer and several plugins including reCAPTCHA and adblocker.
  * [Pyppeteer](https://github.com/miyakogi/pyppeteer) ⚠️ Archived - Unofficial port of Puppeteer to Python.
  * [Browserless](https://browserless.js.org) - Complementary library for Puppeteer with sensible defaults, adblocker and pooling.
  * [Headless Recorder](https://www.checklyhq.com/docs/headless-recorder) - Chrome extension that records your browser interactions and generates a Puppeteer or Playwright script.
* [PhantomJS](https://github.com/ariya/phantomjs) ⚠️ Archived - Headless browser for Node.js.
* [Chromedp](https://github.com/chromedp/chromedp) ⭐ 13,437 | 🐛 0 | 🌐 Go | 📅 2026-12-27 - Browser automation through Chrome DevTools Protocol fully implemented in Go.
* [Capybara](https://github.com/teamcapybara/capybara) ⭐ 10,177 | 🐛 38 | 🌐 Ruby | 📅 2026-12-02 - Driver-agnostic tool and DSL to write automation tests in Ruby.
* [Codeception](https://github.com/codeception/codeception) ⭐ 4,848 | 🐛 109 | 🌐 PHP | 📅 2026-12-31 - PHP end-to-end testing with BDD style.
* [CodeceptJS](https://github.com/Codeception/CodeceptJS) ⭐ 4,253 | 🐛 161 | 🌐 JavaScript | 📅 2026-12-31 - BDD style tests with support for multiple headless browsers.
* [Erik](https://github.com/phimage/Erik) ⭐ 610 | 🐛 8 | 🌐 Swift | 📅 2022-08-05 - Headless browser for functional tests in Swift, based on WebKit and [Kanna](https://github.com/tid-kijyun/Kanna) ⭐ 2,486 | 🐛 15 | 🌐 Swift | 📅 2026-12-28.
* [SimpleBrowser](https://github.com/SimpleBrowserDotNet/SimpleBrowser) ⭐ 365 | 🐛 20 | 🌐 C# | 📅 2023-11-26 - Browser automation engine build on .NET.
* [Wendigo](https://github.com/angrykoala/wendigo) ⭐ 153 | 🐛 21 | 🌐 JavaScript | 📅 2024-03-08 - Test-oriented automation tool built on top of Puppeteer.
* [WebParsy](https://github.com/joseconstela/webparsy) ⭐ 48 | 🐛 19 | 🌐 JavaScript | 📅 2022-12-30 - Web scraping library and CLI using Puppeteer and YAML.
* [Puppetflow](https://github.com/puppetflow/puppetflow) ⭐ 3 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-08 - Self-hosted Puppeteer platform for building, scheduling, and monitoring browser automation workflows.
* [Axiom](https://axiom.ai) - No code browser automation tool, like Zapier.
* [Browserflow](https://browserflow.app) - Chrome extension to automate your local browser or in the cloud.
* [Cypress](https://www.cypress.io) - E2E testing for JavaScript through a browser.
* [Endtest](https://endtest.io) - Cloud-based codeless automated testing.
* [Katalon Recorder](https://chrome.google.com/webstore/detail/katalon-recorder-selenium/ljdobmomdgdljniojadhoplhkpialdid) - A solution to kick-start test automation for small companies & start-ups.
* [Mechanize](https://mechanize.readthedocs.io/en/latest) - Programmatic web browser emulation in Python.
* [QAWolf](https://docs.qawolf.com) - Create Puppeteer tests by recording actions.
* [PhantomBuster](https://phantombuster.com) - Automate web scraping and actions without coding.
* [Selenium](https://www.seleniumhq.org) - Suite to automate multiple browsers in different platforms.
  * [PHP-Webdriver](https://github.com/php-webdriver/php-webdriver) ⭐ 5,187 | 🐛 38 | 🌐 PHP | 📅 2026-12-31 - PHP Client for Selenium/WebDriver.
* [Splinter](https://splinter.readthedocs.io/en/latest/index.html) - Python abstraction of existing browser automation tools with a high-level API for testing.
* [TestCafe](https://devexpress.github.io/testcafe) - Full end-to-end testing environment supporting multiple browsers.
* [Watir](http://watir.com) - Ruby library for automating tests powered by Selenium.
* [WebdriverIO](http://webdriver.io) - WebDriver bindings to Node.js that lets you control a browser.

### AI

* [Browser-Use](https://github.com/browser-use/browser-use) ⭐ 124,855 | 🐛 553 | 🌐 Python | 📅 2026-12-28 - Python library and service to automate browsing using AI agents and Chrome DevTools Protocol.
* [Agent Browser](https://github.com/vercel-labs/agent-browser) ⭐ 57,216 | 🐛 550 | 🌐 Rust | 📅 2026-12-30 - Fast browser automation CLI for AI agents with semantic snapshots, session persistence, and MCP support.
* [Playwright MCP](https://github.com/microsoft/playwright-mcp) ⭐ 41,750 | 🐛 5 | 🌐 TypeScript | 📅 2027-01-01 - Provides browser automation capabilities using [Playwright](https://github.com/microsoft/playwright) ⭐ 104,162 | 🐛 41 | 🌐 TypeScript | 📅 2027-01-02
* [Skyvern](https://github.com/Skyvern-AI/Skyvern) ⭐ 23,802 | 🐛 353 | 🌐 Python | 📅 2027-01-02 - Use prompts + AI to automate actions in the browser.
* [e2e](https://github.com/e2e-inc/e2e) ⭐ 15,511 | 🐛 222 | 🌐 TypeScript | 📅 2027-01-02 - End-to-end testing framework with a Playwright browser engine, natural-language agent steps, and replay of verified actions.
* [Nanobrowser](https://github.com/nanobrowser/nanobrowser) ⭐ 14,724 | 🐛 118 | 🌐 TypeScript | 📅 2026-12-29 - Open-source Chrome/Edge extension that runs AI agents in your own browser to automate web tasks.
* [CamoFox Browser](https://github.com/jo-inc/camofox-browser) ⭐ 12,922 | 🐛 31 | 🌐 JavaScript | 📅 2027-01-01 - Stealth headless browser for AI agents built on a Firefox fork with C++ fingerprint spoofing to bypass Cloudflare, Akamai, and bot detection.
* [Openwork](https://github.com/accomplish-ai/openwork) ⭐ 10,743 | 🐛 13 | 📅 2026-08-13 - MIT-licensed, open alternative to Anthropic's Cowork. Supports multiple LLM providers for launching computer-use agents to automate browser workflows.
* [Steel Browser](https://github.com/steel-dev/steel-browser) ⭐ 8,176 | 🐛 114 | 🌐 TypeScript | 📅 2027-01-01 - Open-source browser sandbox and API for AI agents with session-backed automation, screenshots, PDFs, and anti-bot tooling.
* [Webcmd](https://github.com/agentrhq/webcmd) ⭐ 2,820 | 🐛 52 | 🌐 TypeScript | 📅 2026-12-26 - CLI that learns a site's navigation once and compiles it into reusable deterministic commands for AI agents.
* [OpenAdapt](https://github.com/OpenAdaptAI/OpenAdapt) ⭐ 1,963 | 🐛 31 | 🌐 Python | 📅 2026-12-31 - Open-source verified browser and desktop automation engine with independent post-action read-back, drift halting, and signed Ed25519 DSSE receipts.
* [Libretto](https://github.com/saffron-health/libretto) ⭐ 913 | 🐛 22 | 🌐 TypeScript | 📅 2026-11-15 - Open-source Playwright-based toolkit and CLI for coding agents to inspect pages, capture network traffic, record actions, and generate automation scripts.
* [bdg](https://github.com/szymdzum/browser-debugger-cli) ⭐ 191 | 🐛 26 | 🌐 TypeScript | 📅 2026-12-11 - Command line tool for coding agents to drive and debug Chrome over the DevTools Protocol, with commands for the DOM, network and console.
* [Clawbrowser](https://github.com/clawbrowser/clawbrowser) ⭐ 154 | 🐛 3 | 🌐 C++ | 📅 2026-12-08 - Managed Chromium runtime for AI agents with isolated profiles, built-in fingerprint and proxy management, exposed over CDP for Playwright and Puppeteer.
* [onUI](https://github.com/onllm-dev/onUI) ⭐ 111 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-07 - Browser extension and MCP server for annotation-first UI pair programming with AI agents.
* [Alumnium](https://alumnium.ai) - Open-source AI-powered test automation library on top of Playwright/Selenium.
* [BrowserBook](https://browserbook.com) - AI-powered browser automation IDE with inline browser & coding agent built on top of Playwright.
* [Firecrawl](https://docs.firecrawl.dev/features/browser) - Browser sandbox for AI agents to interact with live pages using prompts or Playwright code, with no local setup.

### Related tools

* [Cheerio](https://github.com/cheeriojs/cheerio) ⭐ 30,574 | 🐛 84 | 🌐 TypeScript | 📅 2027-01-02 - jQuery implementation in Node.js for DOM emulation.
* [jsdom](https://github.com/jsdom/jsdom) ⭐ 21,794 | 🐛 199 | 🌐 JavaScript | 📅 2026-12-31 - DOM implementation in Node.js to emulate real browsers.
* [Node-crawler](https://github.com/bda-research/node-crawler) ⭐ 6,795 | 🐛 29 | 🌐 TypeScript | 📅 2026-06-18 - Web Crawler/Spider for Node.js using server-side DOM.
* [X-Ray](https://github.com/matthewmueller/x-ray) ⭐ 5,897 | 🐛 74 | 🌐 JavaScript | 📅 2026-08-31 - Web Scraper with composable API and extra drivers.
* [Spider](https://github.com/spider-rs/spider) ⭐ 2,914 | 🐛 1 | 🌐 Rust | 📅 2026-12-31 - Web crawler and scraper in Rust that runs over HTTP and launches headless Chrome only on pages that need JavaScript.
* [Buglesstack](https://buglesstack.com/) - Debugging platform for browser automation tools.
* [Postman](https://www.getpostman.com) - API requests and development tool with automation options.

## Articles

* [Cucumber Browser Automation](https://cucumber.io/docs/guides/browser-automation) - Guide for [BDD](https://en.wikipedia.org/wiki/Behavior-driven_development) testing using Selenium with Cucumber.
* [Guide to Web Automation](https://hackernoon.com/guide-to-web-automation-889557804453) - Guide covering different tools and techniques for web automation.
* [Martin Fowler - PageObject](https://martinfowler.com/bliki/PageObject.html) - An article describing the basic concepts of page object pattern.
* [Modern Web Automation With Python and Selenium](https://realpython.com/modern-web-automation-with-python-and-selenium) - Tutorial for getting started with Selenium in Python.

## Resources

* [Awesome Web Scraping](https://github.com/lorien/awesome-web-scraping) ⭐ 8,319 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-31 - Comprehensive list of tools, programming libraries and web services used in web scraping.
* [HeadlessBrowsers](https://github.com/dhamaniasad/HeadlessBrowsers) ⭐ 6,714 | 🐛 27 | 📅 2025-10-12 - Detailed list of multiple headless browsers.
* [Awesome Selenium](https://github.com/christian-bromann/awesome-selenium#readme) ⭐ 1,143 | 🐛 27 | 📅 2026-09-19 - Curated list of Selenium resources and related tools.
* [WebDriver Specification](https://www.w3.org/TR/webdriver1) - Standard definition of agents to control a browser.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
