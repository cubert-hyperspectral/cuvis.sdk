# Branding

Shared branding assets for the cuvis repositories.

## README banner

The banner comes in a light and a dark variant.
GitHub picks the matching one based on the reader's color scheme.
Renderers without `<picture>` support (e.g. PyPI) fall back to the light variant.

Paste this at the top of a repository's README:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cubert-hyperspectral/cuvis.sdk/main/branding/logo/banner_dark.png">
  <img alt="Cubert banner" src="https://raw.githubusercontent.com/cubert-hyperspectral/cuvis.sdk/main/branding/logo/banner.png">
</picture>
```

| Light | Dark |
| --- | --- |
| ![Light banner](logo/banner.png) | ![Dark banner](logo/banner_dark.png) |
