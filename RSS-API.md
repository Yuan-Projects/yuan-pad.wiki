* GET `index.php?action=rss`

    Response:

    ```
    <?xml version="1.0" encoding="utf-8"?>
    <rss version="2.0">
        <channel>
        <title>test</title>
        <link>localhost/yuan-pad/index.php</link>
        <language>en</language>
        <pubDate>Sat, 19 Dec 2015 07:17:49 UTC</pubDate>
        <lastBuildDate>Sat, 19 Dec 2015 07:17:49 UTC</lastBuildDate>
      <item><title>anonymous2</title><pubDate>12-19 11:33</pubDate><description><![CDATA[hello 22]]></description></item>
      <item><title>anonymous1</title><pubDate>12-19 11:33</pubDate><description><![CDATA[hello]]></description></item>
      </channel>
    </rss>
    ```