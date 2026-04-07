# figma-diff

Design audit tool for the TikTok Infra Design team. Paste two Figma screen URLs, enter your personal API token, and get an annotated redline showing exactly what needs updating.

## How to use

1. Open the tool in a browser
2. Paste the **old screen** Figma URL (the outdated design)
3. Paste the **new reference** Figma URL (the updated standard)
4. Enter your **Figma personal access token** (get it at figma.com/settings → Security)
5. Hit **Run audit**

The tool will:
- Fetch both nodes via the Figma REST API
- Compare typography, color, sizing, and layout properties
- Generate a screenshot of the old screen with numbered redline markers
- List every difference with the old → new token values

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npm i -g vercel
cd figma-diff-tool
vercel --prod
```

### Option 2: GitHub + Vercel dashboard
1. Push this folder to a GitHub repo
2. Go to vercel.com → New Project → import repo
3. Framework: Other / Static
4. Deploy

## Adjustments

Use the sliders in the UI to adjust:
- **Border radius** — phone frame corner rounding
- **Marker opacity** — how visible the annotation dots are
- **Screen scale** — size of the screenshot preview

## API token security

The token is never stored or sent anywhere except directly to `api.figma.com`. It lives only in the browser session. For team use, you can pre-fill it via a URL parameter: `?token=figd_xxx` (only do this on a secure internal URL, not a public link).

## Extending with design token standards

To hard-code your team's design standards (so the diff knows what *should* be the correct values), edit the `diffNodes` function in `index.html` and add your token registry at the top of the script block.
