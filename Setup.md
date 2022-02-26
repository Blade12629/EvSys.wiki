The setup is pretty straightforward, simply drop the scripts inside your server scripts folder and then setup the config:

- Config Name: Events.cfg

|Name|Value|Default|Description|
|--|--|--|--|
|IsEnabled|bool|false|Is the event system enabled?|
|EventCheckDelay|TimeSpan|00:00:00:01|How often should we update events? (dd:hh:mm:ss)|

Example:
```
IsEnabled=true
EventCheckDelay=00:00:00:01
```