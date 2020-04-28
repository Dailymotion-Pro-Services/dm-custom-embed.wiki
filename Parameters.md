There are several parameters to make this player works

1. cpeId: string;
This is mandatory, you can get CPE ID from partner HQ on template tabs, inside embed menu. If you have more than 1 you need to separate it with ",". If you have different behavior between desktop and mobile, you need 2 CPE ID

2. sort: string;
This is mandatory, which sort to use. List of available values: https://developer.dailymotion.com/api#video-sort-filter

3. owners: string;
This is mandatory, you can put xid OR username of the channels to search. To put more than 1 you can separate by ","

4. category: string;
Category to filter. List of available values: https://api.dailymotion.com/channels

5. excludeIds: string;
xid of videos to exclude. To put more than on id you can separate by ","

6. searchInPlaylist: string | boolean;   
Search in a playlist ? provide playlist xid OR false

7. syndication: string;
Syndication key. You need this if the video you show is not yours
    
8. queueEnable: boolean;
Enable video queue. This is a hidden container on the right side contained some thumbnails, you can see it when you hover the video player or waiting for the video ends
    
9. queueEnableNext: boolean;
Enable video queue autoplay next. This is a function that fired when the video ends

10. controls: boolean;   
Shows player controls
    
11. adsParams: string;
Parameter to be included on every embedding the player
    
12. language: string;
Language of videos. List of available values here: https://developer.dailymotion.com/api/partners#languages

13. keywordsSelector: string;
Define which meta tag you'll use for contextual embed. If you leave it blank it will get the `<h1>`
    
14. getUpdatedVideo: boolean;
Assign false for the video inventory that is not up to date
    
15. preVideoTitle: string;
Title before video player. I.E. "See also:, Recommended videos"
    
16. showVideoTitle: boolean;
Show a video title or not, set true if need to show video title
    
17. showInfoCard: boolean;
Info of the video in a card below the video player. If you show the Info Card then you don't need to set `showVideoTitle`
    
18. pipAtStart: boolean;
Show Picture-in-Picture at start
    
19. noStp: boolean;
No scroll to play, it means when the video is on a viewport the video need to click by a user
    
20. noPip: boolean;
Disable Picture-in-Picture

21. scrollToPause: boolean;
Set the video to pause when it is not in the viewport
    


**How to write it on code**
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