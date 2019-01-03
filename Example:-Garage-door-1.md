Prerequisites:
 - Basic javascript knowledge

This page will use an example to help explain how the whole system works in general.

Lets say I have a laptop and a garage door, and I want to open the garage door remotely. Both the garage door and my laptop are connected to the server through the internet.

```
           internet connection           internet connection 
My laptop <-------------------> server <--------------------> garage door
```

When I click the 'open' button on the browser, Javascript on the *browser* runs, sending a command to the server. The command tells the server to publish a message. The message has a name, and a data. The name in this case would be `garage door:open`. The data can be any javascript object.

When the server receives the command it broadcasts the message to everyone who is subscribed. When the garage door initially connects to the server, it sends the server a command, saying that it wants to subscribe to any messages matching `garage door:*`. That means, when my laptop sends the message, only the garage door will receive it.

Finally, when the garage door receives the message `garage door:open`, it opens the door.

Note that the naming of the message is arbitrary, for example, a message could be called `garage door in house in america:*`

For obvious security reasons, messages and commands from different users are completely isolated from each other. 
