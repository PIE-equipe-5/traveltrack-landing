# Travel Track — launch page

Landing page for **Travel Track**, a web app for discovering the stories behind places near you (architecture, food, culture) and completing on-site quests to earn XP. Launch is planned for **December 18, 2026**.

The page introduces the concept, shows three sourced anecdotes that anyone can read without an account, explains how quests work, and lets visitors sign up to be notified at launch. The page content is in French.

## Repository contents

| File | Purpose |
| --- | --- |
| `travel-track-landing-v2.html` | The whole page: HTML, CSS and JavaScript in a single file, with no dependencies and no build step. |

## Running locally

Opening `travel-track-landing-v2.html` in a browser is enough.

To serve it the way it will be served in production:

```sh
python -m http.server 8000
# then open http://localhost:8000/travel-track-landing-v2.html
```

## Page structure

1. **Header**: logo, launch pill with a countdown (`J-n`, computed in the browser), headline and call-to-action buttons.
2. **Two ways to explore** (`#experiences`): read the stories, then explore on site.
3. **Anecdotes** (`#anecdotes`): three cards (architecture, food, culture), each linking to its source.
4. **Quests** (`#quetes`): find a place, go there, check in.
5. **The app**: the three steps of using it.
6. **Sign-up** (`#prevenir`): email form with a consent checkbox.

## Styling

- Font: Montserrat (Google Fonts).
- Colors are CSS variables in `:root` (accent `#E2552A`).
- Dark theme follows `prefers-color-scheme`; force a theme with `data-theme="light"` or `data-theme="dark"` on `<html>`.
- Responsive layout, no framework.

## Before going live: connect the sign-up form

Until a service is configured, the form sends nothing and shows a message saying sign-up is not connected yet.

1. Deploy a server endpoint (for example `/api/subscribe`) that checks consent and adds the address to a mailing list (for example Brevo, through its API).
2. Set its URL in the `SUBSCRIBE_ENDPOINT` constant at the top of the page's `<script>`.
3. **Never put an API key in the HTML file**: every visitor could read it. It must stay on the server.

The endpoint receives a JSON `POST`:

```json
{ "email": "exemple@email.com", "consent": true, "source": "landing-page-travel-track" }
```

Any 2xx response counts as success; any other status shows an error message.

## Editing content

- **Launch date**: it appears in the text (header, sections, footer, `description` meta tag) and in the countdown (`new Date(2026, 11, 18)` — months start at 0). Update every place.
- **Anecdotes**: each card is an `<article class="card">` inside `#anecdotes`. Keep a source link for every fact.
