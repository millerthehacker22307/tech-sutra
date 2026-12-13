# Tech Sutra

Daily tech news, decoded — AI, cybersecurity, gadgets, startups and science in simple, plain English, plus a News Quest game.

Live: https://tech-sutra-gilt.vercel.app

## The Problem

Technology news is often written for insiders: full of jargon, long articles and paywalls. A reader who just wants to know what happened in AI, cybersecurity or gadgets — and why it matters — has to wade through noise, and there is little that makes keeping up with tech actually fun.

## Why I Built It

I built Tech Sutra as a daily tech news site and a companion LinkedIn page, to explain the day's technology stories clearly and briefly, and to turn reading the news into a game with News Quest so people come back to learn rather than just scroll.

## How It Works

The site is a single static page, `index.html`. It shows the day's top stories — real, verified stories, each linked to its source — with a newsletter signup form. A separate page, `game.html`, hosts News Quest, a quiz-style game based on the news. The repository also contains `sitemap.xml` and `robots.txt` for search engines, a Google site-verification file and the site logo.

## Technologies Used

- HTML and CSS (no framework)
- Vanilla JavaScript for the site and the News Quest game
- No build step and no backend
- Vercel for hosting

## Architecture

Tech Sutra is a static site with no server code. `index.html` is the news homepage, `game.html` is the News Quest game, and `tech-sutra-logo.png` is the site logo. `sitemap.xml` and `robots.txt` describe the site to search engines, and the Google verification HTML file proves ownership of the site to Google Search Console. Because there is no build step, the files in the repository are exactly the files that are deployed.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel and deploy with no build command. The newsletter form is static: it shows a confirmation message on submit and does not store the address anywhere.

## Limitations

- Stories are updated by editing the page by hand; there is no automatic news feed or content management system.
- The newsletter form does not store subscribers, because there is no backend.
- There are no user accounts, comments or personalised recommendations.

## What I'd Improve Next

- Add an automated news feed so stories update without hand-editing the page.
- Connect the newsletter form to a real mailing list service.
- Add more News Quest levels, a leaderboard and daily challenges.
- Add topic filters and a search box for older stories.

## Engineering Decisions

- **A single static page over a framework or CMS:** a news page and a game need no server, so plain HTML/CSS/JS keeps the site fast, free to host and trivial to deploy, with nothing to break.
- **Hand-written stories over an automated feed:** each top story is real, verified and linked to its source, so the site publishes fewer, trustworthy stories rather than an unfiltered feed.
- **A static newsletter form over a backend form:** with no server there is nowhere to store addresses, so the form honestly shows a confirmation message instead of pretending to subscribe the reader; a real mailing list is a planned improvement.
- **A separate game page over embedding the game in the homepage:** the news page stays fast and focused, while News Quest has its own page and scope.
