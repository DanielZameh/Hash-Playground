# Hash Playground

An interactive look at the avalanche effect: change one character and see how much of a hash changes with it.

![Two similar inputs and their very different SHA-256 hashes](docs/screenshot.png)

## What it does

- Compares two inputs with SHA-256, SHA-1 or MD5
- Highlights every hex character that differs
- Measures the percentage of flipped bits

## How it works

SHA hashes come from the browser's Web Crypto API. MD5 is written in plain JavaScript because Web Crypto does not include it. MD5 and SHA-1 are here for comparison only and should not be used for security.

## Run it

Open `index.html` in a browser. If hosted, it needs HTTPS, because browsers only expose Web Crypto on secure pages.
