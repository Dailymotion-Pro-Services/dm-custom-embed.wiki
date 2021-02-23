The Referrer-Policy HTTP header controls how much referrer information (sent via the Referer header) should be included with requests. You can read more on this [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) documentation.

To implement it, just do it as you add it to the element, but do it in the `div` video container. The example below

```html
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74" sort="recent" owners="yourchannelname" referrerpolicy="no-referrer-when-downgrade"></div>
<div class="dm-player" cpeId="5df6e56e3e8c0962957f6a74" sort="recent" owners="yourchannelname" referrerpolicy="origin"></div>
```

For the possible value, you can visit this [Referrer Policy Syntax](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy#syntax) link.