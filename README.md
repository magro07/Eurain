# Eurain

A pro-Europe animated background featuring Matrix-style digital rain in EU colors.

## Features

- **EU Matrix Rain** — falling digits in EU blue (`#003399`) and gold (`#FFCC00`)
- **EU stars (★)** scattered throughout the rain
- **Glowing effects** with shadow blur for a neon aesthetic
- **Responsive** — adapts to any screen size
- **Zero dependencies** — single HTML file with canvas + vanilla JS

## Usage

Open `index.html` in any modern browser, or serve it with any static file server:

```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`.

## Customization

Edit the constants at the top of the `<script>` block:

| Constant | Description | Default |
|----------|-------------|---------|
| `EU_BLUE` | Primary blue | `#003399` |
| `EU_GOLD` | Primary gold | `#FFCC00` |
| `fontSize` | Character size | `16` |
| `speeds` | Fall speed range | `0.5 – 2.0` |

## License

MIT
