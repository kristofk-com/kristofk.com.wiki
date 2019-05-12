This website supports embedding audio files thanks to [Open embed](https://jekyllcodex.org/without-plugin/open-embed/).

How to embed audio:
1. Drop your audio file link ending in `.mp3` anywhere in a post.
2. Paste this at the very end of the post:
    ```html
    <script src="/js/jquery.min.js"></script>
    {% include open-embed.html %}
    ```
