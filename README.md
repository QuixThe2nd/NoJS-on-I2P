# NoJS on I2P

A Firefox add-on that blocks JavaScript on `.i2p` sites, except the ones you allow.

**[Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/nojs-on-i2p/)**

## How it works

When you open an `.i2p` page, the add-on tells Firefox not to run any scripts on it. Other websites are not affected.

Blocking is on as soon as you install it. If the list of allowed sites can't be read, scripts stay blocked.

## Allow a site

Some sites don't work without JavaScript. To allow one:

1. Open the add-on's settings from the Firefox add-ons page.
2. Add the site's hostname on its own line, such as `example.i2p`. Leave out `http://` and anything after the name.
3. Save, then reload the site.

Each hostname is matched exactly, so list subdomains separately.

## Before you install

- Firefox must already be set up to open `.i2p` sites through an I2P router. The add-on does not include I2P.
- Blocking scripts does not make you anonymous.
- Use version 1.0.2 or later. Earlier versions did not block scripts.
- On blocked pages, the add-on replaces the site's own Content Security Policy header.

## You might also like

- [NoJS on Onion](https://addons.mozilla.org/firefox/addon/nojs-on-onion/) ([source](https://github.com/QuixThe2nd/NoJS-on-Onion)): the same script blocking for `.onion` sites.
- [I2P Everywhere](https://addons.mozilla.org/firefox/addon/i2p-everywhere/) ([source](https://github.com/QuixThe2nd/I2P-Everywhere)): opens the I2P version of a site when it offers one.
- [Domain Redirector](https://addons.mozilla.org/firefox/addon/domain-redirector/): send any domain to another one with your own rules.
