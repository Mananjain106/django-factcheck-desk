# Fact-Check Image Desk: Django template tags

## Use it when

You run a site for fact-checkers handling viral images and want a face search or detector right on the page: Our desk's working notes and tools for tracing recycled photos.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

`{% face_search_widget %}` and `{% ai_detector_widget %}` render the snippets using `settings.FACESEEK_REF`. The HTML builder is plain Python so it is tested without a Django project.

## Quick start

- Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- Set `FACESEEK_REF = "YOURCODE"` in settings.
- `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

For searching beyond your own collection there is the FaceSeek API (https://www.faceseek.online/resources#api). Read its terms first.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Small and still changing.
