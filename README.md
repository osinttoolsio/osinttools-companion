# OSINTtools companion: an OSINT browser extension

Select an email address, phone number, username, domain or IP address on any web page, right-click it, and see which OSINT tools take it. Free, no account, and your lead is not sent to us.

**[Install it from the Chrome Web Store](https://chromewebstore.google.com/detail/fpjbkojgnkihbclkipeolmlookgpngcb?utm_source=github&utm_medium=readme&utm_campaign=extension)** · **[Install it from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/osinttools-io/?utm_source=github&utm_medium=readme&utm_campaign=extension)** · [How it works](https://osinttools.io/extension/) · [Privacy](https://osinttools.io/privacy/)

![A web page with jane@example.com selected and the extension's right-click item. Beside it, the panel lists Have I Been Pwned, Epieos and Holehe, each with its price and who gets the lead.](images/page-and-panel.webp)

## What it does

An investigation often starts with one detail on a page. The extension matches that detail with the tools in the [OSINTtools.io](https://osinttools.io/) directory and lists them in a panel beside the page, with a short kit chosen by the directory's editors first.

- **Opens the tool with the lead filled in** where the tool's site allows it. For other sites it copies the lead and opens the page.
- **Says who gets the lead before you press.** Each row names the site, whether the tool contacts the target, what it costs and whether it needs an account.
- **Reads a lead without a request**: a phone number's country and formats, the addresses a username would have on each site, the parts of a URL.
- **Writes web searches** for the lead, ready to open in each search engine.
- **Finds the leads in a paragraph**, also when they are written like `hxxps://` and `example[.]com`.

- **Finds the leads on a page**, when you ask for it, and reads file hashes, CVE IDs and AS numbers too.
- **Searches with a picture itself**: a file, a pasted picture or a part of the page you capture.

It finds and opens tools. It does not do the lookups itself, with one exception you switch on: with your own API key for urlscan.io or VirusTotal it can send a URL or a domain there for a scan, each time after you confirm it.

## Browsers

| Browser | Where to get it |
| --- | --- |
| Chrome, Edge, Brave, Opera, Vivaldi | [Chrome Web Store](https://chromewebstore.google.com/detail/fpjbkojgnkihbclkipeolmlookgpngcb?utm_source=github&utm_medium=readme&utm_campaign=extension) |
| Firefox 142 or later | [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/osinttools-io/?utm_source=github&utm_medium=readme&utm_campaign=extension) |

It works on computers, not on phones. The panel is in English, German, Spanish, French, Russian and Chinese.

## How to use it

1. Select the lead on the page. A whole paragraph works too.
2. Right-click it and choose "OSINTtools.io: tools for …".
3. Read the row, then press **Open**, or **Copy and open**.

You can also press the toolbar button or `Alt+Shift+O` with text selected, or type or paste a lead there, or type `osint`, a space and the lead in the address bar.

## What you can look up

| Lead | Tools that take it | Guide |
| --- | --- | --- |
| Email address | [Email OSINT tools](https://osinttools.io/tools/input/email/) | [How to look up an email address](https://osinttools.io/guides/how-to-look-up-an-email-address/) |
| Phone number | [Phone number OSINT tools](https://osinttools.io/tools/input/phone/) | [How to look up a phone number](https://osinttools.io/guides/how-to-look-up-a-phone-number/) |
| Username | [Username OSINT tools](https://osinttools.io/tools/input/username/) | [Username search tools compared](https://osinttools.io/guides/osint-username-tools/) |
| Domain | [Domain OSINT tools](https://osinttools.io/tools/input/domain/) | [Domain tools compared](https://osinttools.io/guides/osint-domain-tools/) |
| IP address | [IP address OSINT tools](https://osinttools.io/tools/input/ip/) | [IP address tools compared](https://osinttools.io/guides/osint-ip-address-tools/) |
| Image | [Image OSINT tools](https://osinttools.io/tools/input/image/) | [Reverse image search tools compared](https://osinttools.io/guides/reverse-image-search-tools/) |

Names, URLs and crypto wallets work as well.

| Phone number details | A username's addresses | Web searches |
| --- | --- | --- |
| ![Country, kind and formats of a phone number](images/phone-details.webp) | ![Links to the address a username would have on each site](images/username-links.webp) | ![Search engine queries for a username, in the dark theme](images/web-searches.webp) |

## Privacy

- It sees selected text, a link or an image only when you choose its item in the right-click menu, or press its button or keys. It reads the text of a page, or captures the tab, only when you ask for that. It does nothing in a page until you press something.
- Your lead is not sent to OSINTtools.io. A tool's site receives it when you open that tool, an image search engine gets a picture when you press its button, and a scan service gets an address when you confirm a scan.
- There are no analytics in it. Once a day it downloads the public list of tools, the same file for everyone. We count those downloads by day and store, as a number only.
- In Chrome it asks for no website when you install it. Its permissions are `contextMenus`, `activeTab`, `scripting`, `sidePanel` and `storage`. The browser asks you to allow urlscan.io or www.virustotal.com only when you add your own API key for it.

Comparing extensions? See [what 22 OSINT browser extensions are allowed to see](https://osinttools.io/guides/osint-browser-extension-permissions/) and the [list of OSINT browser extensions](https://osinttools.io/tools/browser-extensions/).

## Questions

**Is it free?** Yes. Some of the tools it lists are paid, and their rows say so.

**Do I need an API key?** No. Tools open on their own sites. A key is needed only for scans, which are off until you add your own.

**Is the source code here?** No. This repository describes the extension and takes problem reports.

**Something does not work.** Open an issue here, or write to support@osinttools.io. Do not put real people's details in an issue.

## More from OSINTverse

OSINTverse makes this extension and runs the directory. These are its own projects, for the steps around a lookup:

| To do this | Project | Cost |
| --- | --- | --- |
| Search one email, username, phone number or domain across many data sources | [SearchIn](https://osintverse.com/searchin) | Paid |
| Draw how people, accounts and domains connect, with a team | [GraphIn link analysis](https://osintverse.com/graphin) | Paid |
| Install and run open-source OSINT tools on Windows, macOS and Linux | [otinstaller](https://otinstaller.com/) | Free |
| Read investigations and techniques by practitioners | [OSINTblogs](https://osintblogs.com/) | Free |
| Work out the email addresses a person most likely uses | [EmailGuesser](https://osintverse.com/emailguesser) | Free, open source |
| Scan a domain's attack surface | [Spiderfootplus](https://spiderfootplus.com/) | Free, open source |
| Run OSINT lookups from Claude, ChatGPT or Cursor | [OSINTverse MCP](https://osintverse.com/agents) | Paid lookups |

## Who makes it

[OSINTverse](https://osintverse.com/), which also runs the OSINTtools.io directory. The tools it lists are run by other people and have their own terms and privacy policies. Use them lawfully: laws on looking up people differ by country.
