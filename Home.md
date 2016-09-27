

## Examples of supported features
### Send text message 
```php
$botBridge->sendText('Hello');
```
### Send image
```php
$botBridge->sendImg('http://site.com/img.jpg');
```
### Send buttons
```php
$botBridge->->sendButtons($userId, [
                'caption' => 'Do you want get this order?',
                'buttons' => [
                   [
                         'type' => 'postback',
                         'title' => 'Yes',
                         'url' => BotRouter::generatePostBack('order', 'getOrder', [
                              'action' => 'confirm'
                         ]),
                   ],
                    [
                         'type' => 'postback',
                         'title' => 'No',
                         'url' => BotRouter::generatePostBack('order', 'getOrder', [
                              'action' => 'decline'
                         ]),
                   ]
                ],
            ]);
```


to be continued...