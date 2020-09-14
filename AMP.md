We have a different way to support AMP page. Please follow the instruction.

## Host Resources to your server first

**Files you need to host**
```
./dist/dm-amp.min.js
./dist/dm-player.html
```

We will need these files later to be called by amp component

## `amp-video-iframe` required

**Put code below to your `<head>` page**
```
<link rel="preload" as="script" href="https://cdn.ampproject.org/v0/amp-video-iframe-0.1.js">
<script async custom-element="amp-video-iframe" src="https://cdn.ampproject.org/v0/amp-video-iframe-0.1.js"></script>
<!-- Optional -->
<script async custom-element="amp-video-docking" src="https://cdn.ampproject.org/v0/amp-video-docking-0.1.js"></script>
```

## The configuration

```
<amp-video-iframe layout="responsive" width="500" height="281" src="{path/you/put/dm-player.html}" poster="" data-param-cpe-id="{your-cpe-id}" data-param-owners="{yourchannel}" data-param-sort="relevance" data-param-keywords="{your-keywords-here}" autoplay dock></amp-video-iframe>
```