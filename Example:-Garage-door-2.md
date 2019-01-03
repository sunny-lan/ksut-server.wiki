Prerequisites:
 - Read [Example: Garage door 1](https://github.com/sunny-lan/ksut-server/wiki/Example:-Garage-door-1)
 - Basic knowledge of Redis (optional)

Lets say now we want to be able to see whether the garage door is open from my laptop. Here is what would happen for the information to reach the laptop.

1. Laptop connects to server. It tells server it wants to subscribe to the message `write:garage_door_is_open`
2. Garage door detects it is opened
3. Garage door sends a command to the server:
```
  Command name: redis:set
  Parameters:
    key: garage_door_is_open
    value: true 
```
4. Server receives message, telling the database (Redis) to set the variable `garage_door_is_open` to `true`.
5. Next, the server automatically broadcasts a message `write:garage_door_is_open` with the data `true`
6. Since the laptop is subscribed, it receives the message, and displays that the garage door is open.
    
Here is a more complex situation:

1. Garage door detects it is opened
2. Garage door sends a command to the server:
```
  Command name: redis:set
  Parameters:
    key: garage_door_is_open
    value: true 
```
3. Server receives message, telling the database (Redis) to set the variable `garage_door_is_open` to `true`.
4. Next, the server automatically broadcasts a message `write:garage_door_is_open` with the data `true`. However, no one receives the message since the user has not opened their laptop.
5. User logs in. Laptop tells server it wants to subscribe to the message `write:garage_door_is_open`. In addition, the laptop also sends the command:
```
  Command name: redis:get
  Parameters:
    key: garage_door_is_open
```
to which the server returns the value `true`.
