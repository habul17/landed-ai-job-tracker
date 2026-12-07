# Landed

The AI job tracker, from resume to offer. Landed rewrites your resume for each job post, tracks every
application on one board, and runs mock interviews built from the job you applied for.

> **Status:** the landing page is done. The app (resume tailoring, the application board and interview
> practice) is in progress.

![Landed landing page](landing/share.jpg)

## Landing page

A static page in plain HTML, CSS and JavaScript, with no build step.

- **Sections:** a hero with the application board, features, a 3-step start, interview practice,
  questions and a closing call to action.
- **Themes:** light and dark, with a toggle that remembers your choice.
- **Motion:** a pause button for the looping animation, and calmer motion under `prefers-reduced-motion`.

## Run it locally

```bash
cd landing
python3 -m http.server 8000
# open http://localhost:8000
```

Serve it over HTTP: browsers block ES modules on `file://`.

## Structure

```
landing/
  index.html    markup and page styles
  assets/       MIT-licensed UI kit: base styles, motion, layout and UI fragments
  favicon.svg
  share.jpg     social preview image
```

## Roadmap

- Next.js app with sign-up and sign-in
- A board that tracks every application from Saved to Offer
- A resume tailored to each job post
- Resume-to-job matching with embeddings in pgvector
- Mock interviews built from the job post

## Credits

- UI kit in `landing/assets`: MIT License, see [`landing/assets/LICENSE`](landing/assets/LICENSE)
- Product names and logos are trademarks of their owners.
- Font: Host Grotesk from Google Fonts (SIL Open Font License)
