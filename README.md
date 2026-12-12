# Yerba Buena OK — how to edit the site

All the content lives in **data.json**. Edit that file, save it and upload it: the page updates itself.

- `brand` → store name, subtitle, slogan and logo (`img/logo.webp`).
- `contact` → WhatsApp number (digits only, with 549), the visible number and Instagram.
- `hero` → banner texts. `image` is the banner photo and `shape` can be `"libre"` (no cropping, auto-balanced) or `"circulo"`.
- `products` → each yerba: `brand`, `name`, `description`, `intensity` (1 to 5), `categories` (ids from `catalog.filters`), `tag`, `weight`, `price` (leave empty to show "Consultar") and `photo` (image path).
- `catalog.filters` → the filter buttons.
- `messages` → the texts sent via WhatsApp. In `productInquiry`, `{brand}` and `{name}` get replaced automatically.
- `comments.list` → real reviews: `{"t": "text", "n": "Name", "y": "Yerba they bought"}`.
- Everything else (`location`, `shipping`, `about`, `steps`, `cta`, `footer`, `cart`, `actionBar`) holds the texts for each section.

Note: the visible texts in `data.json` are kept in Spanish on purpose — they're what customers in Salta, Argentina actually read on the site. Only the JSON keys (the field names) and this README are in English, so the code stays easy to work with for any developer.

Photos go in the `img/` folder (as `.webp` for fast loading). To add a yerba, copy a block from `products`, change its `id` (don't repeat one) and point `photo` to its image.

Note: to test it on your computer, open it with a local server (for example, the Live Server extension in VS Code). If you double-click index.html to open it, the browser won't let it read data.json and it will use an internal fallback copy instead.
