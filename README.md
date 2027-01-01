# Yummy - Recipe Browser

A recipe app in plain **JavaScript and jQuery** on top of [TheMealDB](https://www.themealdb.com/)
API. Search meals by name, browse them by category, area or main ingredient, and open a
recipe with its ingredients, measures, instructions and video.

**[Live demo](https://yummy-app-phi.vercel.app/)**

## Features

- Live search against TheMealDB, with a loading state and readable error messages when a
  request fails.
- Browse by category, area and ingredient, each in its own view.
- Recipe detail with image, category, area, tags, ingredients and measures, instructions, a
  YouTube link and the original source link.
- Responsive sidebar navigation that collapses to a toggle on small screens.
- A contact form with per-field client-side validation. It validates only; nothing is sent.

## Stack

HTML5 · CSS3 · Bootstrap 5 · JavaScript (ES6) · jQuery 3.7.1 · TheMealDB REST API

There is no build step: the files in this repository are the files that are served.

## Running it locally

Serve the folder over HTTP, for example:

```bash
npx serve .
```

Opening `index.html` straight from `file://` blocks the API calls.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | The shell: sidebar, the four views and the script includes |
| `script.js` | API calls, rendering, navigation and form validation |
| `style.css` | Layout, theme and responsive rules |
| `js/jquery-3.7.1.min.js` | jQuery, vendored locally |
| `assets/` | Logo and blog images |

## Credits

Recipe data and images come from [TheMealDB](https://www.themealdb.com/). Icons come from
Font Awesome; Bootstrap is loaded from a CDN.
