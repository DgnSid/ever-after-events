# Ever After Events — Wedding agency website

A one-page website for a wedding and event agency, built for the Build Together Challenge with **plain HTML, CSS and JavaScript**, no framework.

**Live demo:** [ever-after-event.vercel.app](https://ever-after-event.vercel.app)

## Features

- **Live quote simulator**: pick the number of guests, the venue type, the service package and extras; the estimated price (in FCFA) updates instantly with an animated counter. All prices sit in one `PRICING` object, so the agency can adjust them without touching the logic.
- **AI assistant**: a Chatbase chatbot answers visitors' questions. Its iframe loads only the first time the chat is opened, so it doesn't slow down the page.
- Scroll-reveal animations with `IntersectionObserver`
- Reviews slider with autoplay and manual controls
- Gallery lightbox, closable with Escape or a click outside
- Responsive navigation with an accessible mobile menu (`aria-expanded`)
- Contact form with native validation

## Structure

```
index.html   page content and sections
styles.css   styles and responsive layout
script.js    interactions (navigation, animations, slider, lightbox, simulator, form, chat)
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Author

**Sid DEGUENON**, full stack developer — [GitHub](https://github.com/DgnSid) · [LinkedIn](https://linkedin.com/in/sid-deguenon368561313)
