# Black Umbrella Site

Marketing site for [Black Umbrella](https://github.com/RaBit1337/blackUmbrellaSite) — a small web design and development studio. The page is a single static document styled like a Hyprland / Waybar desktop: tiled “windows,” a fixed status bar, terminal prompts, and monospace typography.

## Live preview

Open `index.html` in any browser, or serve the folder locally:

```bash
# Python
python -m http.server 8080

# Node (npx, no install)
npx --yes serve .
```

Then visit `http://localhost:8080` (port may vary with `serve`).

GitHub Pages can host this repo as-is: enable Pages on `main` with source **Deploy from branch** and root `/`, or use the default `index.html` at the repository root.

## What’s in the repo

| File        | Purpose                                      |
| ----------- | -------------------------------------------- |
| `index.html` | Full site: markup, CSS, and client-side JS |
| `LICENSE`   | MIT License (Copyright Black Umbrella, 2026) |

There is no bundler, framework, or package manager — deploy by copying the file or pointing static hosting at the repository root.

## Site structure

Four scroll sections, mirrored as “workspaces” in the top bar:

1. **Hero** — studio tagline and primary CTA  
2. **Services** — web design, development, e-commerce, maintenance  
3. **About** — studio story and stats  
4. **Contact** — `mailto:hello@blackumbrella.studio` and a client-side form  

The contact form validates input in the browser and shows success/error messages; it does not POST to a server. Wire up your own endpoint or form service if you need real submissions.

## Features

- **Rice / WM aesthetic** — dot-grid background, window chrome, Waybar-style nav, syntax-colored “terminal” copy  
- **Responsive layout** — mobile drawer menu, flexible grids  
- **Accessibility** — `prefers-reduced-motion`, ARIA on the mobile menu, live region for form feedback  
- **Keyboard navigation** — `Alt` + `1`–`4` jump to sections; `Alt` + `Enter` goes to contact (Hyprland-style “Super” hints in the UI)  
- **Scroll spy** — workspace buttons stay in sync while scrolling  
- **No runtime dependencies** — only [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) loaded from Google Fonts  

## Customization

Edit CSS variables at the top of the `<style>` block in `index.html` (`:root`) for colors, spacing, and typography. Section copy, services, and contact email are plain HTML in the same file.

## License

MIT — see [LICENSE](LICENSE).
