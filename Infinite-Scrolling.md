This is an example of how to use this library with Infinite Scrolling. In this example, we are using a third-party library and purely HTML and JS Stuff. This is for limited example only, if you have another case you can open an issue or contact us directly.

**Basic HTML**
```
<article class="main-content article-1">
    <h1>Pasien Covid19 di Indonesia</h1>
    <!-- tag element for video player -->
    <div class="dm-player" owners="kompastv" cpeid="5df6e56e3e8c0962957f6a74" sort="relevance"></div>

    <p>Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?</p>

</article>

<!-- Infinite Scroll placeholder -->
<div class="infinite-scroll--holder" style="min-height: 20px;"></div>
```

**Script CDN (Don't use this for production)**
```
<script src="https://cdn.jsdelivr.net/npm/@dmvs-apac/dm-custom-embed@1.2.7/dist/dm-ce.min.js" async></script>
```
<p style="font-size:.8em">Note: please check again in jsdelivr.com for latest version, maybe the link we provided is not updated</p>

**Scrolling Plugin**
```
<script src="https://cdn.jsdelivr.net/npm/scroll-out@2.2.8/dist/scroll-out.min.js"></script>
```


**HTML Template**
```
<template id="post-template">
    <h1 class="entry-title"></h1>
    <div class="dm-player" owners="kompastv" sort="relevance" showVideoTitle="true"></div>
    <div class="entry-content"></div>
</template>
```


**Listen to scroll**
```
<script type="text/javascript">
    ScrollOut({
        targets: ".infinite-scroll--holder",
        once: true,
        onShown: (e) => {
            /**
             * Create a container element
             *
             */
            const article = document.createElement('article');
            article.className = "article-2";

            /**
             * Dummy data to put it on the HTML
             *
             */
            const data = {
                title: 'Whatever title here',
                content: '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>' +
                    '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>' +
                '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>' +
                '<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>'
            };

            /**
             * Get the template element to the process
             */
            if ('content' in document.createElement('template')) {
                const template = document.querySelector("#post-template");

                /**
                 * Clone the template
                 *
                 */
                const clone = template.content.cloneNode(true);

                /**
                 * Fill the template with data
                 */
                const title = clone.querySelector(".entry-title");
                title.textContent = data.title;

                const content = clone.querySelector('.entry-content');
                content.innerHTML = data.content;

                const player = clone.querySelector('.dm-player');


                article.appendChild(clone);

                /**
                 * Start to render the player to show the video
                 *
                 * We expose this render function for rendering dynamically
                 */
                window.dmce.render(player, data.title);

            }

            /**
             * Get the content placeholder
             */
            const container = document.querySelector('.infinite-scroll--holder');

            /**
             * Last step, append the element to HTML page
             */
            container.appendChild(article);

        }
    });
</script>
```