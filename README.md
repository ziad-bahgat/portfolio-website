# Ziad Bahgat — Personal Portfolio Website

Source code of my personal portfolio site, [ziadbahgat.me](https://ziadbahgat.me): who I am, my experience in HR operations, customer experience and marketing, my CV, and a few posts and moments from my life.

## What is in it
- Single-page portfolio with sections for experience, "What I'm Thinking About" and "Slice of My Life"
- Downloadable CV and contact cards
- Content that loads from Firebase Firestore (see `data/firestore-schema.md`)
- A small admin page (`/admin`) for editing site content, protected by Firebase Auth
- Responsive layout with mobile checks

## Tech
- HTML, CSS and vanilla JavaScript (ES modules)
- Firebase Web SDK (Firestore and Auth)
- Hosted as a static site

## Run locally
Serve the folder with any static server, for example:

```bash
npx serve .
```

The Firebase web config in `js/firebase-config.js` is a public client config. Access to data is controlled by Firestore security rules, not by hiding the key.

## Contact
Website: [ziadbahgat.me](https://ziadbahgat.me)
