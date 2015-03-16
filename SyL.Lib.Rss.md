### Rss Reader

```
<?php
require_once 'SyL/framework/Lib/Rss/SyL_RssClient.php';

date_default_timezone_set('Asia/Tokyo');

$host = 'news.google.com';
$path = '/news?hl=en&ned=us&ie=UTF-8&oe=UTF-8&output=rss';

$client = new SyL_RssClient($host);
$request = $client->createRequest($path);
$response = $client->sendRequest($request);

$channel = $response->getRss()->getChannel();

echo 'title: ' . $channel->getTitle() . "\n";
echo 'link: ' . $channel->getLink() . "\n";
echo 'description: ' . $channel->getDescription() . "\n";
echo 'pubDate: ' . $channel->getPubDate()->format('Y-m-d H:i:s') . "\n";

foreach ($channel->getItems() as $item) {
    echo 'title: ' . $item->getTitle() . "\n";
    echo 'link: ' . $item->getLink() . "\n";
    echo $item->getDescription() . "\n";
}
```