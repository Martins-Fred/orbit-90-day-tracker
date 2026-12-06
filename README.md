# Orbit: your 90 day routine tracker

Hi! I made this first version as a small project we can learn from together. It is a phone friendly web app with a calendar, daily check-ins, routine ticks, small wins, and a simple focus timer. The files are plain HTML, CSS, and JavaScript, so there is no framework to install and no server or account needed for the app itself.

I interpreted “Linux kernel style” as a calm, practical, Linux inspired look and a lightweight build. This is **not** Linux software running inside your iPhone and it does not change iOS. It is a web app that can be added to your iPhone Home Screen.

## What you can do

- Pick a start date and an intention for your 90 day chapter.
- See the days in a calendar and tap any date to record something.
- Add routines and tick off the ones you did that day.
- Save small wins and an optional end of day note.
- Use a 25, 15, or 5 minute focus timer, or log a focus session manually.
- Export your data to a JSON backup or import that backup later.
- Use the cached app shell when offline after the app has loaded once.

There is no streak punishment. An empty day is simply an empty day. The day number shows where you are in the 90 day experiment; it does not grade your life.

## Where your data lives

For now, all tracker information is saved in the browser on the device you use. There is no account, cloud sync, or server. If you clear Safari website data, switch browsers, or change phones, the app's data may not come with you. Use **Your data → Export my data** now and then to keep a backup somewhere safe. A backup includes your personal notes, so treat it as private.

The optional web font is fetched from Google Fonts. If you are offline or that service is unavailable, the app uses the fonts already available on your device.

## Try it on your computer

You do not need to build or install anything. Open `index.html` in a browser to see the basic interface. The offline install feature needs the app to be served from a local web server or an HTTPS website; opening the file directly does not enable that feature.

If you have Python installed, from this folder run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser. Stop the local server with **Ctrl+C**.

## Open the live app

The first version is published here: **[Orbit 90 day tracker](https://martins-fred.github.io/orbit-90-day-tracker/)**.

The source code is in the public [GitHub repository](https://github.com/Martins-Fred/orbit-90-day-tracker). To find the website settings, open that repository, choose **Settings → Pages**, and you will see that GitHub Pages publishes the `main` branch from the root folder. New commits to `main` will trigger another site build.

To add it to your iPhone, open the app link in Safari, tap **Share → Add to Home Screen**, then tap **Add**. You do not need the App Store or an Apple developer membership to use this web app on your own phone.

This repository is public so the free GitHub Pages hosting can serve it. Anyone can see the source code. Do not put private notes, passwords, or other personal data in the repository. Your tracker entries are stored in the browser on your device; they are not uploaded to GitHub.

GitHub Pages is free for public repositories on GitHub Free. Publishing a separate native app through Apple's App Store is a different route and Apple currently lists its Developer Program at **US$99 per year** (local currency may be available). See [Apple's membership details](https://developer.apple.com/help/account/membership/program-enrollment) and [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) for current terms.

## How the pieces fit together

- `index.html` is the page structure: headings, calendar, buttons, forms, and dialogs.
- `styles.css` controls colours, spacing, and how the layout folds down to an iPhone screen. The palette and tabs borrow the familiar feel of a calendar without copying Google's branding.
- `app.js` makes the buttons work. It updates the calendar, handles routine check-ins and timer sessions, and saves or loads the data from browser storage.
- `manifest.webmanifest` tells a compatible browser the app name, icon, and that it should open like an app.
- `sw.js` is a service worker. It caches the app files so the interface can open offline after a successful first load.
- `icon.svg` is the small Orbit app icon.

## A few concepts worth learning

1. **HTML** describes what is on the screen. Try changing a heading in `index.html` and refreshing.
2. **CSS** describes how it looks. In `styles.css`, change `--green` near the top to adjust the main accent colour.
3. **JavaScript** describes what happens. In `app.js`, `renderCalendar()` draws the month and `save()` stores the current tracker state.
4. **Local storage** is small browser storage. This is why the first version needs no login, but also why there is no automatic phone-to-computer sync.
5. **Git** keeps a history of your changes. A good first habit is to save a small change as a commit, then you can compare or undo it later.
6. **A progressive web app (PWA)** is still a website, with a manifest and service worker that let supported browsers install it and cache its files.

## How Fred and Codex made this together

Fred and Codex, an AI developer assistant, collaborated as developer colleagues to generate this first version. Fred brought the idea and direction; Codex helped turn it into a working app and explain the code. The project is a shared learning process: Fred can question, change, or reject any design choice, and Codex can help explain each step. The goal is to build the app together while Fred learns the skills behind it.

## Current limits

- There is no account, sync, reminder notification, or shared data.
- The timer needs the page to remain open; it does not guarantee an iPhone alert if iOS suspends the app.
- Calendar colours are simple activity markers, not a prediction or judgement about your day.
- The browser stores the data locally. Export a backup before deleting browser data.

## License and sharing

This folder does not include a software license yet. You can experiment with it for yourself. Before inviting others to reuse or redistribute it, we should choose a license together so the rules are clear. Making a GitHub repository does not itself mean you have to sell the app or publish it in an app store.
