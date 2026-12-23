# Census 2027 PE field guide app

An installable, offline-first web app for Census 2027 Phase 2 (PE) house-listing work in Gujarat, India. The interface is in Gujarati, the language enumerators work in.

**Live app:** https://achandera-code.github.io/census-2027-pe/

![Home screen](screenshot.png)

## What it is

A single-file web app (`index.html`) with a stylesheet, a web app manifest, a service worker and bundled Gujarati and Latin web fonts. It runs in any modern phone browser, installs to the home screen, and opens without a network connection once it has been loaded once.

## Who it is for

Field enumerators on PE house-listing duty. I am a school teacher in Gujarat and I use it in my own enumerator work. It is built and maintained by one person, A. V. Chandera.

## What is inside

- Field rules for questions 1 to 40 of the house-listing schedule, in one master guide
- 46 field cases, each with its resolution
- Age and status skip-rule checker
- Unknown-age calculator
- One-minute field trap practice test
- Printable checklist and symbol sheet
- 20 training videos
- A Gujarati AI helper that answers a field question inside the app
- Bookmarks for rules you want to keep

## Works offline

`sw.js` caches the app shell, the stylesheet and the fonts. Open the app once while online and add it to your home screen; after that it starts with no network.

## Run it

On a phone, open the live URL and use "Add to home screen".

To run a local copy, serve the folder over HTTP rather than opening the file from disk, because the service worker will not register from `file://`:

    python3 -m http.server 8000

then open http://localhost:8000/.

## Notes

- The home screen shows the author's name and phone number, so other enumerators can reach him.
- The app carries its own warning that information collected in enumeration is confidential under the Census Act 1948, and that screenshots of the PE app should not be shared on messaging apps.

## Licence

MIT. See [LICENSE](LICENSE).
