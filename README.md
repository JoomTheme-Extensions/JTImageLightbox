![JT Image Lightbox for Joomla by JoomTheme Extensions](docs/images/jt-image-lightbox.png)

<p align="center">
  <strong><a href="https://github.com/JoomTheme-Extensions/JTImageLightbox/releases/download/v2.0.0/pkg_jtimagelightbox-2.0.0.zip">Download v2.0.0 ZIP</a></strong> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTImageLightbox/releases/tag/v2.0.0">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTImageLightbox/issues">Support</a>
</p>

<p align="center">Joomla 6.2.2+ &nbsp; · &nbsp; PHP 8.3+ with DOM &nbsp; · &nbsp; GPL-3.0-or-later</p>

**JT Image Lightbox** opens article images in Joomla’s native dialog. Insert a photo with the regular editor, resize it to fit the article and publish. Readers can click the photo to see it at a larger size without leaving the page.

The plugin automatically handles standalone images and links to image files. When an article contains several eligible images, readers can swipe or use the arrow keys to browse them. Existing links to other pages keep working.

## Installation

1. Download **[pkg_jtimagelightbox-2.0.0.zip](https://github.com/JoomTheme-Extensions/JTImageLightbox/releases/download/v2.0.0/pkg_jtimagelightbox-2.0.0.zip)**. Use this installation package instead of GitHub’s automatic source archives.
2. In Joomla Administrator, open **System → Install → Extensions** and upload the ZIP.
3. Open **System → Manage → Plugins** and check that **Content - JT Image Lightbox** is enabled.
4. Add two images to an article. Open the published page, click the first image and press **→** to see the next one.

<details>
<summary>Verify the v2.0.0 package with SHA-256</summary>

```text
54d2323bfd3e286f693ee02adca969dbfb489e32bfcbab6597a5937dfae18476
```

</details>

## Upgrading from JT Image Lightbox Pro 1.1.9

Back up your site and install the ZIP over the existing package. The installer preserves lightbox preferences, removes the old activation helper and switches future updates to GitHub. Clear the Joomla cache after upgrading.

The package keeps the original `pkg_jtimagelightboxpro` identifier so Joomla recognises existing installations. All features are free to use without a licence key or account.

## Choose which images open

| What you want | Setting |
| --- | --- |
| Open ordinary editor images automatically | Keep **Auto-wrap Unlinked Images** enabled. |
| Enlarge images you resized in the editor | Leave **Minimum image width (px)** at **0**. A higher threshold can exclude photos with a small HTML width or a small original file width. |
| Skip a logo or badge | Add `data-jt-skip` to the standalone image or its image link. |
| Select images individually | Choose class mode and add `jt-lightbox` to each image or link you want to open. |
| Leave some articles untouched | Select their categories in **Excluded categories**. |
| Keep remote images out of the gallery | Leave **Ignore external image URLs** enabled. |

### Show a separate high-resolution file

If your editor generated a smaller file, link the thumbnail to the full-size image. The article displays the thumbnail and the dialog loads the linked file.

```html
<a href="images/lake-full.webp">
  <img src="images/lake-preview.webp" alt="Pine trees beside a mountain lake">
</a>
```

## Reader controls

- **Previous and next** — Use the on-screen buttons, arrow keys or a horizontal swipe.
- **Zoom** — Select **+** to enlarge an image and scroll to inspect details. Select **−** to fit it again.
- **Full screen** — Expand the viewer and keep the gallery controls within reach.
- **Escape** — Exit full screen or close the dialog.

You can switch gallery navigation, zoom and full screen on or off independently. The plugin includes English, Turkish, German and French translations.

---

Maintained by **[JoomTheme Extensions](https://github.com/JoomTheme-Extensions)** · [Joomla! Türkiye](https://joomlatr.org/) · [Report an issue](https://github.com/JoomTheme-Extensions/JTImageLightbox/issues) · [License](LICENSE)
