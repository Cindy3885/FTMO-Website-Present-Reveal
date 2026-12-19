
# 🎄 An Early Christmas Present


*A little Christmas surprise, wrapped in code, creativity and love.*

## VIEW PRESENT REVEAL HERE - (https://cindy3885.github.io/FTMO-Website-Present-Reveal/)
## VIEW WEBSITE ONLY - (https://wandering-wind-2e73.cindy-swig26.workers.dev/)


## 🎁 About the Project

An Early Christmas Present is a personalised, interactive Christmas gift experience designed to turn a traditional present unveiling into something a little more magical.

Rather than simply displaying a picture of a wrapped gift, the idea was to create an interactive digital experience where visitors can follow a festive introduction, read a personalised message and click to unwrap a surprise.

For this particular project, the surprise is the unveiling of a website, presented as a Christmas gift.

The concept is also an example of how this type of interactive experience can be adapted and customised for other occasions, announcements, digital gifts or special reveals.

## ✨ The Experience

The webpage takes visitors through a small Christmas journey:

1. **The Christmas Introduction** – A festive welcome creates the atmosphere with falling snow, twinkling fairy lights and seasonal details.
2. **The Personal Message** – A Christmas letter adds warmth and anticipation before the surprise.
3. **The Present Unveiling** – An illustrated gift invites visitors to click and unwrap it.
4. **The Final Reveal** – An animated reveal introduces the website that is being gifted.

The experience is intentionally simple and intuitive, allowing visitors to enjoy the unveiling without complicated navigation or technical knowledge.

## 🎨 Design & Creative Direction

The visual direction focuses on a warm, whimsical Christmas atmosphere rather than a conventional digital greeting card.

Features include:

- Festive Christmas colours and styling.
- Animated falling snow.
- Twinkling Christmas fairy lights.
- An illustrated Christmas present.
- Interactive gift-opening animation.
- Personalised messaging.
- A nostalgic jazz soundtrack.

The intention was to make the unveiling feel like opening a real Christmas present rather than clicking through an ordinary webpage.

## 🎷 Music & Atmosphere

The experience features:

**Velvet in the Shadows (Nostalgic Sax)**  
Artist: Surprising_Media

[Listen to the track on Pixabay](https://pixabay.com/music/smooth-jazz-velvet-in-the-shadows-nostalgic-sax-462840/)

The soundtrack adds a relaxed, nostalgic atmosphere to the experience.

The MP3 is stored locally in the GitHub repository and loaded by the webpage.

*Note: Some browsers restrict automatic audio playback. Visitors may need to interact with the music control to start the soundtrack.*

## 🛠️ Technology & Tools

Built using lightweight web technologies:

- **HTML5** – Page structure and content.
- **CSS3** – Styling, animations, festive effects and responsive layout.
- **JavaScript** – Interactive gift unveiling, music controls and page behaviour.
- **SVG** – Scalable illustrations and decorative elements.
- **GitHub** – Source-code hosting and version control.
- **GitHub Pages** – Website publishing and hosting.

No heavy frameworks or paid development platforms were required.

## 📱 Accessibility & Simplicity

The experience is designed to work directly in a web browser.

- No account registration required.
- No software installation required.
- Simple, intuitive interactions.
- Designed to be enjoyed on different screen sizes.

## 💡 The Idea Behind It

This project started with a simple thought:

**Why should giving someone a present be limited to handing them a wrapped box?**

A little creativity and some code can turn the moment of opening a gift into an experience of its own.

It demonstrates how personal storytelling, visual design and interactive development can come together to create something meaningful.

The concept can be adapted for many different purposes. In this instance, it is being used to reveal a website as a Christmas present. The final destination link and associated code will be updated once the website is ready to be revealed.

Technology doesn't always have to be about productivity, automation or business processes. Sometimes, it can simply be about creating a moment that makes someone smile.

# Family on the Move - Website

**Less routine. More life. More memories.**

## View the website here - (https://wandering-wind-2e73.cindy-swig26.workers.dev/)
## View the personalised game *The Great Camping Getaway* here - (https://fotm-game.cindy-swig26.workers.dev/)
## View "Ask Hannah" here - (https://wandering-wind-2e73.cindy-swig26.workers.dev/AskHannah)

Family on the Move is the home on the web for Gert and Janet, a retired couple who travel South Africa in their caravan, and their three dogs: Hannah, Dezi and Lexi. This repository holds the public website, a small camping game, a chat mascot called Hannah, and a private dashboard for the creators.

Everything runs on free services. No secret or API key is stored in this repository or in any page.

## What is in it

| Part | What it is |
|---|---|
| Storybook home page | An illustrated book that opens and turns pages, with an optional night-sounds button (owl, frogs, crackling campfire) |
| Content pages | Our Story, Meet the Family, Giveaways Art and Merch (with a photo lightbox), Work With Us, Contact |
| Ask Hannah | A chat page where visitors talk to Hannah, the Africanis. Her replies come from an AI model, and she can search the web for travel questions and shows her sources |
| The Great Camping Getaway | A single-file browser game: drive up a mountain pass, dodge hazards, reach campsite 12, then take on the braaibroodjie challenge |
| Creator HQ | A private, password-protected dashboard with budget, visitors, game plays, enquiries, sponsors and a trip planner |

## How it is built

### Front end
Plain HTML, CSS and JavaScript with no framework and no build step on the server. The pages were designed as small components (a template plus a little logic). A tiny runtime, `runtime.js`, fills in the templates in the browser, and Python scripts assemble the components into ordinary static `.html` files. The 1440 by 960 layout of the home page scales to fit any screen, so the book is always fully visible without scrolling, and phones get a compact portrait layout. Fonts are Lora, IM Fell English and Caveat from Google Fonts.

### The game
One HTML file drawn on a `<canvas>`, written in vanilla JavaScript. Sound is generated live with the Web Audio API, so there are no audio files. It works with keyboard, touch pads and mouse, fits any screen, and has a full-screen mode. It sends only anonymous counters (started, finished) to the analytics Worker.

### Hosting
Cloudflare. The static site and the game are served from Cloudflare's network, and the back-end code runs as Cloudflare Workers.

### Hannah's brain
A Cloudflare Worker (`hannah-worker.js`).

- The model is Meta Llama 3.1 8B Instruct, run on Cloudflare Workers AI (free tier).
- For questions that need current facts, the Worker calls the Tavily search API, hands the results to the model, and returns the answer with source links and a short "check the details" note.
- Tavily's key is stored as a Worker secret named `TAVILY_API_KEY`. It never reaches the browser.
- Hannah only knows what the public site says. She is never given private data, and she does not reveal the family's location or travel schedule.
- A GET request to the Worker returns a small status message, which makes it easy to check that the AI and the search are connected.

### Creator HQ and analytics
A second Worker (`creator-worker.js`) with a Cloudflare D1 database (SQLite).

- **Counting.** Pages send a tiny anonymous message when they load or when a button is clicked (WhatsApp, email, Facebook, game, merch). The Worker adds one to a daily counter. It stores no cookies, no IP addresses and no personal data.
- **Signing in.** The password is a Worker secret (`DASH_PASSWORD`), so it is in no file. Login compares it in constant time, locks out an address after 5 wrong tries in 15 minutes, and issues a signed token (HMAC-SHA-256) that lasts 12 hours.
- **Dashboard data.** Budget, enquiries, sponsors and the planner are saved as one JSON document in D1, behind the sign-in.
- **Smart report.** Rules turn the counts into plain-English insights and tips (weekly change, top page, game finish rate). A Cron Trigger runs every day at 20:00 South African time and stores a snapshot. If Workers AI is attached, it also writes a short summary using only the numbers it is given.

## Repository layout

```
site/            The website. Uploaded folder to Cloudflare.
  index.html, OurStory.html, MeetFamily.html, Giveaways.html,
  WorkWithUs.html, AskHannah.html, Contact.html, creator.html
  runtime.js, track.js, config.js, img/
game/index.html  The game (one file)
workers/
  hannah-worker.js
  creator-worker.js
  schema.sql
SETUP.md         
```

## Privacy and safety choices

- The public chat has no access to private dashboard data.
- Visitor analytics are counts only.
- No keys or passwords are committed. Secrets live in Cloudflare Worker settings.
- `creator.html` is marked `noindex`, and its data is only returned to a signed-in session.

## Credits

Created by Cindy Swigelaar for Gert, Janet, Hannah, Dezi and Lexi. All rights reserved. Story, photographs and artwork belong to the family.

Created by **Cindy Swigelaar**


---

**Project:** An Early Christmas Present  
**Creator:** Cindy Swigelaar  
**Year:** 2026  
**Purpose:** Interactive digital gift unveiling  


