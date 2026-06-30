# WP Image Optimizer Lite

A lightweight WordPress plugin that compresses JPG/PNG images on upload and generates WebP copies — entirely locally using PHP's built-in GD or Imagick libraries. No external APIs, no paid services, no data ever leaves your server.

## Features

- **Automatic compression** of JPG, JPEG, and PNG images on upload (configurable JPEG quality, default 82%)
- **WebP conversion** — generates a `.webp` copy alongside the original (originals are never deleted)
- **Auto-detection** of GD/Imagick WebP support, with the option disabled gracefully if unsupported
- **Bulk optimize** existing Media Library images via AJAX with a live progress bar
- **Statistics dashboard** — images optimized, total space saved, WebP images created
- **Native WordPress admin UI** — no Bootstrap, no Tailwind, just core WP styles
- Built with OOP architecture, nonces, capability checks, and sanitized/escaped I/O throughout

## Requirements

- WordPress 6.0+
- PHP 7.4+
- GD or Imagick PHP extension (for WebP conversion specifically)

## Installation

1. Download the latest release ZIP or clone this repo into `wp-content/plugins/`.
2. In WordPress admin, go to **Plugins → Add New → Upload Plugin** (if using the ZIP), or activate directly from **Plugins** (if cloned).
3. Go to **Media → Image Optimizer** to configure settings and run bulk optimization.

## Usage

### Settings

Under **Media → Image Optimizer** you can configure:

| Setting | Description |
|---|---|
| Automatic Optimization | Enable/disable optimization on upload |
| WebP Conversion | Enable/disable WebP copy generation |
| JPEG Quality | Slider, 50–100 (default 82) |

### Bulk Optimize

Click **Optimize Existing Images** to process every JPG/PNG already in your Media Library. Images are processed in small batches via AJAX with a visible progress bar, so it won't time out on large libraries.

## File Structure

```
wp-image-optimizer-lite/
├── wp-image-optimizer-lite.php   # Plugin bootstrap
├── uninstall.php                 # Cleanup on uninstall
├── readme.txt                    # WordPress.org plugin readme
├── assets/
│   ├── css/admin.css
│   └── js/admin.js
└── includes/
    ├── class-admin.php           # Admin menu & settings page UI
    ├── class-settings.php        # Settings registration & storage
    ├── class-optimizer.php       # Core compression logic + upload hook
    ├── class-webp.php            # WebP generation (GD/Imagick)
    ├── class-bulk.php            # Bulk optimize query/processing helpers
    └── class-ajax.php            # AJAX endpoints for bulk optimize
```

## How It Works

- Compression hooks into `wp_handle_upload`, running **before** WordPress generates thumbnail sizes — so all derived image sizes inherit the savings from the optimized original.
- GD is tried first (lighter weight); Imagick is used as a fallback if GD isn't available.
- Bulk optimize processes images in batches of 5 per AJAX request to avoid PHP timeouts.
- Stats only increment when a file actually shrinks or a WebP is successfully created, so re-running bulk optimize won't inflate numbers artificially.

## Uninstalling

Deleting the plugin via the WordPress admin removes its options (`wpiol_settings`, `wpiol_stats`) and the per-attachment `_wpiol_optimized` postmeta. **Image files themselves are never deleted.**

## License

GPL v2 — see [LICENSE](https://www.gnu.org/licenses/gpl-2.0.html).

## Author

[NRW India](https://wp.nrwone.in)
