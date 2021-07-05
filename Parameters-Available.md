There are several parameters to make your player custom embed work. The first 3 are mandatory, the rest is optional.

1. cpeId: string;

This is mandatory, you can get CPE ID from Dailymotion partner HQ in the template tab, inside the embed menu. If you have more than 1 video player template (for instance if you have several web domains), you need to separate them with ",". If you want to apply different behaviors between desktop and mobile, you need 2 CPE IDs for instance.

2. sort: string;

This is mandatory, this will determine which sorting method to use to retrieve a video from your catalog or 2nd parties catalog. An example could be relevance, visited in the last month, or most recent. Now you can have more than 1 sorting parameter by adding your next sort param using a comma (**don't add space please**). List of available values: https://developer.dailymotion.com/api#video-sort-filter

3. owners: string;

This is mandatory, you need to put the username of the channels from which the script will search content. If your channel name URL is www.dailymotion.com/channelABC then your username is channelABC. This is case sensitive, meaning channelABC is not the same as Channelabc. To put more than 1 you can separate by ","

4. category: string;

Content category to filter. List of available values: https://api.dailymotion.com/channels

5. excludeIds: string;

xid of videos to exclude. You can find the xid of any video by going on dailymotion.com and looking at the URL address in your browser for a given video. To put more than one id, you can separate them by ","

6. searchInPlaylist: string | boolean;

Search in a playlist ? Just provide playlist xid OR false

7. syndication: string;

Syndication key. Needed if the video content does not belong to your channel/network of channels AND/OR if you embed the Dailymotion video player into specific 3rd party environments (Google AMP, Facebook IA, OTT products, in-app, operated but not owned web domains...). This enhances tracking and targeting.
    
8. queueEnable: boolean;

Enable video queue. This is a hidden container on the right side of the video player which displays a playlist of related video contents or most recently contents uploaded by your channel, you can see it when you hover on the video player or when the video ends
    
9. queueEnableNext: boolean;

Enable the next video in the queue to autoplay next. This is a function that fires when the video ends

10. controls: boolean;

Shows player controls
    
11. adsParams: string;

The parameter to be included on every embed of the player
    
12. language: string;

Language of the video if you want to target specific languages only for a website. List of available values here: https://developer.dailymotion.com/api/partners#languages

13. keywordsSelector: string;

Define which meta tag you will use for the contextual embed. If you leave it blank it will get the `<h1>` the words in the meta tag will be chunked, sanitized, and matched against your own video catalog or the video catalog of the 3rd parties you include in your script.

14. rangeDay: number[];

This is related to the `sort` parameter for finding video based on range day. It can be 30 days, 1 day, or 120 days. The range day is from today to the value defined. The format depends on the `sort` parameter. E.g. `sort="relevance,recent,random" rangeDay="7,10,0"` orr `sort="recent,random" rangeDay="30,0"` (**don't add space please**)
    
14. getUpdatedVideo: boolean;

Assign false for the video catalog that is not up to date
    
15. preVideoTitle: string;

A custom section title before the video player embed, i.e. "See also: Recommended videos"
    
16. showVideoTitle: boolean;

The show video title or not, set true if need to show video title
    
17. showInfoCard: boolean;
Info of the video in a card below the video player. If you show the Info Card then you don't need to set `showVideoTitle` as the info card contains both video title, description, and publisher logo.

18. showOutsidePlaylist: boolean;
Showing the playlist outside the player. By default, the value is `false` and the playlist is inside the video player.

19. adHideControls: boolean;
It's a hack to hide the Dailymotion controls to make a user can click/tap the skip button. Once the ad finish/end the controls will appear again.

20. closeButton: boolean;
It's custom close button to close the video player
    
21. pipAtStart: boolean;
Show Picture-in-Picture at the start (at the start means as soon as the web page loads). PIP player is a floating player that appears in one of the corners of your web page, based on your choice.
    
22. noStp: boolean;
No scroll to play: this means that when the video is in viewport it will be in click to play and will require user interaction
    
23. noPip: boolean;
Disable Picture-in-Picture

24. scrollToPause: boolean;
Set the video to pause when it is not in the viewport

25. startDate: string;
Set a start date to find a video. You should follow this format "YYYY-MM-DD" e.g. "2020-04-01"

26. videoId: string;
Set video-id directly to the tag

27. blockKeywords: string;
Set block keywords

**How to write it on code**
```
<div class="dm-player"
   sort="relevance,recent,random"
   owners="yourchannelname"
   category="categoryname"
   excludeIds="videoid,videoid"
   searchInPlaylist="playlisId"
   syndication="syndicationId"
   controls="false"
   adsParams="contextual"
   cpeid="5df6e56e3e8c0962957f6a74,5df6e56e3e8c0962957f6a74"
   keywordsSelector="meta[name='keywords']"
   rangeDay="30,0,30"
   getUpdatedVideo="true"
   preVideoTitle="See also:"
   showVideoTitle="true"
   showInfoCard="true"
   showOutsidePlaylist="false"
   adHideControls="false"
   closeButton="false"
   autoPlayMute="true"
   queueEnable="false"
   queueEnableNext="false"
   pipAtStart="true"
   noStp="false"
   noPip="false"
   scrollToPause="true"
   startDate="2020-04-01"
   videoId="x7webup"
   blockKeywords="restricted,keywords,here"
></div>
```

### Overwrite Default Style

This library is built on top of HTML, CSS, and JS. For style, you just need to overwrite the default value.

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