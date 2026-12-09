# Katharina Stengg’s website

A static personal website built with HTML, CSS and JavaScript.

## Run locally

You need Python 3 and a web browser. There are no packages to install or build steps to run.

Open a terminal in this repository’s root folder (the folder containing `index.html`), then run:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173) in your browser. Keep the terminal open while using the preview.

Use the local server instead of opening an HTML file directly: the navigation, profile and footer are loaded with JavaScript `fetch`, which may fail with `file://` URLs.

## Stop the server

Press **Ctrl+C** in the terminal running the server. Closing the browser tab alone does not stop it.

If port 4173 is already in use, choose another port:

```sh
python3 -m http.server 4174 --bind 127.0.0.1
```

Then open [http://127.0.0.1:4174](http://127.0.0.1:4174).

## Edit the website

Edit the files below and refresh the browser to see changes. The server does not automatically reload the page.

| File or folder | Content |
| --- | --- |
| `index.html` | Homepage and latest news |
| `publications.html` | Research, publications and talks |
| `cv.html` | Experience and education |
| `teaching.html` | Courses and course topics |
| `pr.html` | In the News |
| `hobbies.html` | Beyond Research |
| `includes/` | Shared navigation, profile and footer |
| `assets/style.css` | Layout, typography and signature color palette |
| `main.js` | Shared content loading, active navigation and footer year |
| `images/` | Portraits and other images |

The palette is defined in the `:root` variables at the top of `assets/style.css`.

Local preview changes are not automatically published to the live website.
