## Installation

There are 2 ways to attach this library to your website. First, download the library and host it to your server. Second, using cdn on jsdelivr, for this we only suggest for test/development purposes.

1. Download latest release in this repository [latest release](https://github.com/DMVS-APAC/dm-custom-embed/releases)
2. You can use cdn directly for test purposes using this [latest version cdn](https://cdn.jsdelivr.net/npm/@dmvs-apac/dm-custom-embed/dist/dm-ce.min.js)

### Start Embedding

You need to do 2 things to embed the video.

1. Put the script in a very bottom before body end in your website `<script src="{your-url-path}"></script>`.
2. Add `<div class="dm-player" {params}></div>` in your body content. The best place to put this tag is in the middle of the article. We will show the params available below.

### Params Available

There are params available for you to use

```
interface InfPlayer {
    
    // Language of videos. List of available values here: https://developer.dailymotion.com/api/partners#languages
    language: string;

    //Which sort to use. List of available values: https://developer.dailymotion.com/api#video-sort-filter
    sort: string;

    // xid OR username of the channels to search separated by ","
    owners: string;

    //Category to filter. List of available values: https://api.dailymotion.com/channels
    category: string;

    // xid of videos to exclude separated by ","
    excludeIds: string;

    // Search in a playlist ? provide playlist xid OR false
    searchInPlaylist: string | boolean;

    // Syndication key. You need this if the video you show is not yours
    syndication: string;

    // Enable video queue. This is a hidden container on the right side contained some thumbnails,
    // you can see it when you hover the video player or waiting for the video ends
    queueEnable: boolean;

    // Enable video queue autoplay next. This is a function that fired when the video ends
    queueEnableNext: boolean;

    // Shows player controls
    controls: boolean;

    // Parameter to be included on every embedding the player
    adsParams: string;

    // You can get CPE ID from partner HQ on template tabs, inside embed menu. If you have more than 1
    // you need to separate it with ",". If you have different behavior between desktop and mobile, you
    // need 2 CPEID
    cpeId: string;

    // Define which meta tag you'll use for contextual embed. If you leave it blank it will get the `<h1>`
    keywordsSelector: string;

    // Assign false for the video inventory that is not up to date
    getUpdatedVideo?: boolean;

    // Title before video player. I.E. "See also:"
    preVideoTitle?: string;

    // Show video title or not, set true if need to show video title
    showVideoTitle?: boolean;

    // Info of the video in a card below the video player
    showInfoCard?: boolean;

    ////// Config to player

    // Picture-in-Picture at start
    pipAtStart?: boolean;

    // No scroll to play
    noStp?: boolean;

    // No Picture-in-Picture
    noPip?: boolean;

    ///// Config to the CPE script

    // Set video to pause when it is not in viewport
    scrollToPause?: boolean;

    // Activate sound on scroll to play
    stpSound?: boolean;

    // Video auto play
    autoPlayMute: boolean;

}
```

**Sample code**
```
<div class="dm-player"
   sort="relevance"
   owners="yourchannelname"
   category="categoryname"
   excludeIds="videoid,videoid"
   searchInPlaylist="playlisId"
   syndication="syndicationId"
   controls="false"
   adsParams="contextual"
   cpeid="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74"
   keywordsSelector="meta[name='keywords']"
   getUpdatedVideo="true"
   preVideoTitle="See also:"
   showVideoTitle="true"
   showInfoCard="true"
   autoPlayMute="true"
   queueEnable="false"
   queueEnableNext="false"
   pipAtStart="true"
   noStp="false"
   noPip="false"
   scrollToPause="true"
   stpSound="fase"
></div>
```

### Overwrite Default Style

This library is built on top of HTML, CSS, and JS. For style, you just need to overwrite default value.

```
<div class="dm-player">
<style>
   .dm-player {
      // For pre video title
      --dm-video-align: center;
      --dm-video-margin: 8px 0;
      --dm-video-style: normal;
      --dm-video-color: #000;
      --dm-video-size: 1em;
      --dm-video-weight: 700;

      // For video title
      --dm-title-align: center;
      --dm-title-margin: 8px 0;
      --dm-title-style: italic;
      --dm-title-color: inherit;
      --dm-title-size: 1em;
      --dm-title-weight: 400;

      // Info card
      --dm-info-card-bg: #eee;
      --dm-info-card-padding: 8px 13px;
      --dm-info-card-align: left;

      // Video description
      --dm-desc-align: left;
      --dm-desc-margin: 0 0 8px;
      --dm-desc-style: normal;
      --dm-desc-color: inherit;
      --dm-desc-size: .9em;
      --dm-desc-weight: inherit;
   }
</style>
</div>
```