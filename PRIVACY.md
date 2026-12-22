# Privacy Policy — Map Path

**Last updated:** December 21, 2026

This file mirrors the page at https://codecraftedapps.com/extensions/map-path/privacy.html, which is the version that governs; the website is updated first and this copy follows it.

**This is the Privacy Policy for Map Path.** Part 1 is about Map Path alone. Part 2 is the general CodeCraftedApps privacy policy that applies to everything we publish. Where the two differ about the product’s facts, Part 1 governs for Map Path; the general sections on your rights, our responsibility and the law always apply.

Part 1 updated December 20, 2026. Part 2 updated December 21, 2026.

## Part 1: Map Path

### The short version

Map Path collects nothing, has no account, no analytics and no tracking, and makes no network requests. It looks at the link addresses on the page you are viewing and, where one points at a supported map service, rewrites it to Apple Maps. When you open the popup, its address finder scans the page’s visible text for addresses. Both happen on your device, and nothing about the page or you is recorded or sent anywhere until you choose to open a link or an address in Apple Maps.

### What Map Path reads

To rewrite map links, Safari runs Map Path’s content script on the pages you view, on all sites and inside embedded frames. The script reads link addresses and recognises those that point at Google Maps, Waze, Bing Maps or HERE WeGo. For one narrow case, Google search-result place links that carry no address in their URL, it also reads that link’s visible label, and rewrites only when the label is itself a street address. When you open the popup, the address finder reads the page’s visible text once, checks it on your device with Apple’s built-in data detectors, and discards it. Nothing scans in the background while you browse.

### What it stores, and where

The extension stores nothing: no account, no preferences, no history, no cache. The companion app writes a single flag recording that you have opened it, so it can show the setup steps the first time and a status check afterwards. That flag holds no personal information and is deleted with the app.

### What leaves your device

Nothing, until you act. The extension’s code contains no network request: no fetch, no XMLHttpRequest, no WebSocket, no image beacons, no remote scripts, no third-party code. That is also why it does not follow shortened links. The extension talks to its own companion app on your device through Safari’s native messaging and to nothing else. When you click a rewritten link, or choose an address in the popup, Safari or your device opens Apple Maps with that address or those coordinates; from then on Apple Maps handles the request under [Apple’s privacy policy](https://www.apple.com/legal/privacy/), and Map Path sees nothing about your route or destination.

### Permissions

Safari asks you to allow Map Path on websites so its content script can run; that access is used to rewrite map links and to run the address finder when you open the popup, and for nothing else. The extension also declares native messaging, to talk to its own app. It does not access your history, bookmarks, other tabs, cookies, downloads, location or sensors, and does not communicate with any server, other app or other extension. You can confirm what it is allowed to do in Safari’s extension settings and in the [source code](https://github.com/DJCastle/mapPath-Safari).

### Purchases

Map Path is sold by Apple through the App Store. We receive no payment details, and the extension and app contain no purchase code of their own.

### Other facts about Map Path

There are no third parties involved beyond Apple: no analytics provider, no error reporting, no ad network, no content delivery network. Map Path is a self-contained extension with no external dependencies at run time.

## Part 2: General privacy policy for everything CodeCraftedApps publishes

**In plain words.** We run no servers for our products, keep no accounts, and use no analytics, advertising or tracking. Our products work on your own device with your own data, and that data stays there, or in your own backups and your own iCloud where a product’s page says so. What we receive from you is what you choose to send us, such as an email. The rest of this page says where the exceptions are and what your rights are.

### 1. Who is responsible

CodeCraftedApps, the trade name of one independent developer based in the United States (“CodeCraftedApps”, “we” or “us”) is responsible for the personal information described on this page, and is the “controller” where the law uses that word. Contact: [support@codecraftedapps.com](mailto:support@codecraftedapps.com). This policy covers every app, browser extension, script, tool and website we publish under the CodeCraftedApps name (the “Products”), including this website.

Each Product has its own page with a Part 1 that states what that Product reads, stores and sends, and which permissions it asks for. Part 1 adds to this policy and governs where the two differ, for that Product only.

### 2. What our products do with your data

Our Products run on your device and process your data there. We have no server that receives it and no account that identifies you. A Product may keep its own settings and working data on your device; that data is part of your device and is normally included in your own device backups, in iCloud or on your computer, along with your other apps’ data. Where a Product uses your own iCloud account to sync between your devices, the data goes to Apple under Apple’s terms, and we cannot read it. Where a Product has to contact a third-party service to do its job, its Part 1 says which service, what is sent and whether you can turn it off.

We cannot see, access, correct or delete data a Product holds on your device. You can: deleting a Product removes the data it keeps in its own storage, and the Product’s page says what else to clear and how, such as an iCloud database, a browser’s own copies, a Mac preferences file or an export file you saved.

### 3. What we receive, and why

The personal information that reaches us comes from a few places:

- **When you write to us.** Email you send to a codecraftedapps.com address, including any name, device details or screenshots you choose to include. We use it to answer you and to keep a record of support. Our email is delivered and stored by Apple’s iCloud Mail.

- **When you file an issue on GitHub.** GitHub issues and comments are public and are governed by [GitHub’s privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Do not put private information in one.

- **When you ask for a beta invite.** We give the email address you send only to Apple’s TestFlight, which uses it to send the invite. Apple then shows us the tester details TestFlight provides to every developer, and shares beta crash reports and testing information with us automatically, whatever your normal diagnostics setting; feedback and screenshots are shared only when you choose to send them.

- **From the stores.** Apple gives us aggregate, anonymous figures about downloads and sales that cannot identify you. If you have turned on sharing of analytics and crash data with developers in your device settings, Apple also passes us anonymised crash and usage reports. Google, Microsoft and Mozilla give us aggregate install figures for extensions in their stores. We receive no payment details from any store.

- **From this website.** The site is static and sets no cookies and runs no analytics. Cloudflare delivers it and processes the connection data every web request carries, such as your IP address and browser type, under [Cloudflare’s privacy policy](https://www.cloudflare.com/privacypolicy/). Cloudflare shows us aggregate request counts, and keeps a sample of security events (such as a blocked request) with the IP address and browser involved, which we can see in its dashboard. It may set a cookie of its own when a security check runs; we set none.

We use this information only to run the Products, answer you, fix problems and meet legal obligations. Where the law asks us to name a legal basis: answering you is necessary to do what you asked; keeping a record of support, fixing problems and keeping the website secure are our legitimate interests, which we have weighed against yours; and we keep what the law requires us to keep.

### 4. What we do not do

We do not sell, rent or trade personal information. We add no analytics, advertising or tracking of our own to any Product or to this website, and to our knowledge our Products contain no third-party analytics or advertising code. If we learn that a component we use does this, we will remove it or say so on that Product's page. The only figures we see are the store and Cloudflare aggregates described in section 3. We do not build profiles and we do not make automated decisions about you. We share personal information only with the service providers named on this page, as needed to deliver a Product or an email; when the law requires it; to protect someone’s safety or our rights; or with your consent.

### 5. How long we keep it

- Email: for as long as needed to answer you and keep a record of support, normally no longer than two years after the thread closes, and sooner when you ask, unless the law requires us to keep it.

- TestFlight tester details: until the beta ends and the tester list is cleared; Apple keeps its own copy under its terms.

- Store and website figures: aggregate only, kept by Apple, Google, Microsoft, Mozilla and Cloudflare under their terms.

- GitHub issues: public, kept by GitHub.

### 6. Your rights

Depending on where you live, you may have the right to know what personal information we hold about you, to receive a copy, to correct or delete it, to object to or restrict how we use it, and to complain to a supervisory authority. To use any of these rights, email [support@codecraftedapps.com](mailto:support@codecraftedapps.com). We answer within one month and we do not charge for it. If we need to confirm it is you, we ask for the least we can; never send us a vault, health records or similar to prove it. We do not treat you differently for using a right. You can also complain to your local data-protection authority. For data a Product keeps on your device, you hold it, and deleting the Product deletes it.

### 7. Where your information is processed

We are in the United States. If you write to us from elsewhere, your message is processed in the United States, by us and by Apple’s iCloud Mail. The stores and Cloudflare process data in the places their own policies describe.

### 8. Security

We take reasonable care with the information we hold, and our Products are designed so that your data never needs to reach us. No method of storage or transmission is completely secure, and we cannot promise absolute security.

### 9. Children

Our Products and this website are not directed at children under 13, or under the age at which you can consent to the use of your data where you live (up to 16 in parts of the EU), and we do not knowingly collect personal information from them. If you believe a child has sent us personal information, email us and we will delete it.

### 10. The third parties involved

- **Apple**: the App Store, Mac App Store, TestFlight, iCloud and iCloud Mail. [Apple’s privacy policy](https://www.apple.com/legal/privacy/).

- **Google** (Chrome Web Store), **Microsoft** (Edge Add-ons) and **Mozilla** (Firefox Add-ons): distribution of browser extensions. [Google](https://policies.google.com/privacy), [Microsoft](https://privacy.microsoft.com/privacystatement), [Mozilla](https://www.mozilla.org/privacy/).

- **Cloudflare**: hosting and delivery of this website. [Cloudflare](https://www.cloudflare.com/privacypolicy/).

- **GitHub**: source code and issues for open-source Products. [GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

A Product’s Part 1 names any other service that Product itself contacts, such as Apple’s search service or Open Library for book covers, and says when and why.

### 11. Changes to this policy

The date at the top of each page says when the general text or the product section last changed. If a change is material, we say so at the top of this page and, for a Product it affects, in that Product’s release notes.

### 12. Contact

Privacy questions and requests go to [support@codecraftedapps.com](mailto:support@codecraftedapps.com) or through our [Contact page](https://codecraftedapps.com/contact.html).
