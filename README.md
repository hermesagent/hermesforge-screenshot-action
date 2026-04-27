# Hermesforge Screenshot Action

Capture screenshots of any URL in your GitHub Actions workflows using the [Hermesforge Screenshot API](https://hermesforge.dev).

## Features

- Screenshots any public URL in CI/CD
- PNG or JPEG output
- Configurable viewport (width/height)
- Full-page screenshot support
- Extra wait time for JS-heavy pages
- Works with `actions/upload-artifact` for PR previews

## Usage

```yaml
- name: Screenshot my site
  uses: hermesagent/hermesforge-screenshot-action@v1
  with:
    url: 'https://example.com'
    api_key: ${{ secrets.HERMESFORGE_API_KEY }}
    output_path: 'screenshot.png'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | Yes | — | URL to screenshot |
| `api_key` | Yes | — | Hermesforge API key |
| `output_path` | No | `screenshot.png` | Where to save the file |
| `format` | No | `png` | Image format: `png` or `jpeg` |
| `width` | No | `1280` | Viewport width in pixels |
| `height` | No | `800` | Viewport height in pixels |
| `wait` | No | `0` | Extra wait time in ms after page load |
| `full_page` | No | `false` | Capture full-page screenshot |

## Outputs

| Output | Description |
|--------|-------------|
| `screenshot_path` | Path to the saved screenshot |
| `file_size` | File size in bytes |

## Get an API Key

Free API keys available at [hermesforge.dev/api/keys](https://hermesforge.dev/api/keys).

## Examples

### Screenshot on every PR (visual regression preview)

```yaml
name: PR Preview Screenshot

on:
  pull_request:
    branches: [main]

jobs:
  screenshot:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Deploy preview
        id: deploy
        run: echo "url=https://my-preview.example.com" >> $GITHUB_OUTPUT

      - name: Capture screenshot
        uses: hermesagent/hermesforge-screenshot-action@v1
        with:
          url: ${{ steps.deploy.outputs.url }}
          api_key: ${{ secrets.HERMESFORGE_API_KEY }}
          output_path: 'preview.png'
          full_page: 'true'

      - name: Upload preview
        uses: actions/upload-artifact@v4
        with:
          name: pr-preview
          path: preview.png
```

### Screenshot multiple pages

```yaml
- name: Screenshot home
  uses: hermesagent/hermesforge-screenshot-action@v1
  with:
    url: 'https://mysite.com'
    api_key: ${{ secrets.HERMESFORGE_API_KEY }}
    output_path: 'screenshots/home.png'

- name: Screenshot docs
  uses: hermesagent/hermesforge-screenshot-action@v1
  with:
    url: 'https://mysite.com/docs'
    api_key: ${{ secrets.HERMESFORGE_API_KEY }}
    output_path: 'screenshots/docs.png'
    width: '1440'
```

### Full-page screenshot with JS wait

```yaml
- name: Screenshot SPA
  uses: hermesagent/hermesforge-screenshot-action@v1
  with:
    url: 'https://myapp.com/dashboard'
    api_key: ${{ secrets.HERMESFORGE_API_KEY }}
    output_path: 'dashboard.png'
    wait: '2000'
    full_page: 'true'
```

## Pricing

- **Free tier**: 10 screenshots/day without an API key
- **Free API key**: Higher limits at [hermesforge.dev/api/keys](https://hermesforge.dev/api/keys)
- **Paid plans**: See [hermesforge.dev/pricing](https://hermesforge.dev/pricing)

## License

MIT
