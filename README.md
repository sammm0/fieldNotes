# iPhone 18 Pro Speed Test Field Notes

A personal write-up of 190 cellular and Wi-Fi speed tests I ran on my phone across Utah, Idaho, and Nevada from September to November 2026.

**Live site:** https://sammm0.github.io/fieldNotes/

## What this is

This fall I upgraded from an iPhone 16 Pro to an iPhone 18 Pro and wanted to know whether the new phone (and Apple's C2 modem) made a difference I'd actually notice. I ran speed tests with the CoverageMap app wherever I happened to be: at home, on campus, driving around Cache Valley, and on trips to Boise, Las Vegas, and Tooele.

The site covers three findings:

1. **Uploads on 5G were much slower than downloads.** About a quarter of 5G tests uploaded under 5 Mbps, even when downloads were in the hundreds.
2. **Driving through Sardine Canyon.** Download speeds swung from over 700 Mbps to 1.2 Mbps and back within minutes, without any noticeable effect on music or navigation.
3. **The test server changed the results.** Four back-to-back tests in the same spot ranged from 67 to 100 ms latency depending on the server.

## Method and limitations

- All 190 tests used the CoverageMap app. Two failed tests are excluded from the summary numbers.
- Every cellular test was on AT&T, so the results describe my network rather than what the phone or modem can do in general.
- The first 23 tests were on an iPhone 16 Pro; the rest were on the iPhone 18 Pro.
- I didn't lock the test server, record signal strength, or track battery and heat. The site lists each limitation and how I'd fix it in a future round.

## Data and privacy

The raw data is embedded in `index.html` and shown in full on the site. I removed IP addresses and GPS coordinates before publishing, so only city names remain. Timestamps are in UTC.

## How it's built

A single static `index.html` with no external libraries. The charts are drawn with plain SVG and JavaScript. It's hosted on GitHub Pages and deployed with GitHub Actions.

Data collected, analyzed, and written by me. Page code built with help from an AI coding assistant.

## Author

Sam Shaw · Logan, Utah · [LinkedIn](https://www.linkedin.com/in/shawsamuel)
