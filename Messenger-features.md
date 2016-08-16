## Send buttons.
```php
$buttons[] = [
    'type' => 'postback',
    'title' => 'Yes',
    'url' => BotRouter::generatePostBack('order', 'accept',  ['orderId' => 11]),
];
$buttons[] = [
    'type' => 'postback',
    'title' => 'No',
    'url' => BotRouter::generatePostBack('order', 'decline',  ['orderId' => 11]),
];
$this->botBridge->sendButtons(self::$user->getSourceId(), [
    'caption' => 'Confirm order?',
    'buttons' => $buttons,
]);
```