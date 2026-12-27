# WebEd CMS — Static Prototype

A static front-end prototype for a blog and content-management system, built with HTML, CSS and Bootstrap 4.6. It demonstrates the layout of a public blog and administrative screens for managing posts.

## Pages

- `index.html` — blog listing with sample post cards.
- `blog.html` — individual article layout with a title, author, date and body.
- `editor.html` — editor dashboard with placeholder create, edit and delete controls.
- `create.html` — new-post form with headline, content and author fields.
- `assets/css/` — shared stylesheet assets.

## Preview locally

Open `index.html` in a web browser, or serve the repository from a local terminal:

```bash
python -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000). Internet access is needed for CDN-hosted Bootstrap, Font Awesome, jQuery and Popper resources.

## Scope

This is a UI prototype. Post content and controls are placeholders; no backend, database, authentication or persistent post management is implemented.
