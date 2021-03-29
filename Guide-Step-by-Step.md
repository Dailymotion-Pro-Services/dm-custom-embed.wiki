## Installation

There are 2 ways to attach this library to your website. First, download the library and host it to your server. 
Second, using cdn on jsdelivr, for this we only suggest for test/development purposes.

1. Use our CDN to keep using our latest version [dm-ce.min.js](https://srvr.dmvs-apac.com/dm-ce.min.js)
2. Build your own script (for developer). Download the latest version in this repository [main branch](https://github.com/DMVS-APAC/dm-custom-embed/). Open a terminal and go to the folder then do some commands below. The script created in `dist` folder

```sh
npm install
npm run prod
```


### Start Embedding

You need to do 2 things to embed the video.

1. Put the script at the very bottom before body end in your website `<script src="https://srvr.dmvs-apac.com/dm-ce.min.js"></script>`.
2. Add `<div class="dm-player" {params}></div>` in your body content. The best place to put this tag is in the middle of the article. We will show a sample below.

### Standard Embed Tag

```
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74" sort="relevance" owners="yourchannelname"></div>
```

### Embed with a section title before video player

By default, the text position is on the `center`

```
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74" sort="relevance" owners="yourchannelname" preVideoTitle="See also:"></div>
```

### Embed with the video title 

By default, the text position is on the `center` and the font style is `italic`

```
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74" sort="relevance" owners="yourchannelname" showVideoTitle="true"></div>
```

### Embed with info card below the player

The info card is a card which contains altogether the video title, description, and logo of the publisher to provide greater context to your users.

```
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74" sort="relevance" owners="yourchannelname" showInfoCard="true"></div>
```