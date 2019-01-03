Commands are sent to the server in order to interact with it.

To make things shorter, commands will be shown in the form 

**command name(parameter 1:type, parameter 2:type, ...)**

# Redis

These commands interact with the database on the server. In general, commands follow the same form as specified on [https://redis.io/commands](https://redis.io/commands).

### redis:publish(channel:string, message:any)
Publishes `message` onto the channel named `channel`.

Example:
```
redis:publish('garage door', 'open') -- broadcasts 'open' on the channel named 'garage door'
```

### redis:subscribe(channel:string)
Subscribes to the channel named `channel`. Wildcards are supported.

Example:
```
redis:subscribe('garage door:*') -- subscribes to all channels beginning with 'garage door:'
```

### redis:unsubscribe(channel:string)
unsubscribes from the channel named `channel`. Wildcards are supported.

Example:
```
redis:unsubscribe('garage door:*') -- unsubscribes from all channels beginning with 'garage door:'
```

### redis:get(key:string)
Returns the value of the variable named `key` in the database.

Example:
```
redis:get('garage_door:is_open') -- returns the value of the variable named 'garage_door:is_open'
```

### redis:set(key:string, value:any)
Sets the value of the variable named `key` to the value `value`.

Example:
```
redis:set('garage_door:is_open', true) -- sets the variable named 'garage_door:is_open' to true
```