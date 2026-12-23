# MerchantE Developer Center

Documentation site built with [Fern](https://buildwithfern.com).

## Layout

- `fern/docs.yml`: navigation, theme, and site settings.
- `fern/pages/`: guide and landing pages.
- `fern/specs/`: OpenAPI specs that generate the API reference and the YAML downloads.
- `fern/assets/`: CSS, fonts, logos, and page images.

## Preview locally

```bash
# run from the repo root
fern docs dev       # http://localhost:3000
```

If the download fails with `fetch failed`, set `NODE_OPTIONS=--use-system-ca` first.
