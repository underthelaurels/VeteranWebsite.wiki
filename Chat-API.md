## /chat/send
For sending a message to a channel
### Params:
* **message** - message being sent
* **sender** - sender sending the message
* **sender_color** - color of the sender
* **channel_id** - channel_id of the channel being sent to

### Returns:
JSON like:
```javascript
{
"status":"success" || "failure",
"message":"added message to channel" || "failed to add message to channel"
}
```

## /chat/poll
For polling a channel
### Params:
* **channel_id** - channel_id of the channel being sent to

### Returns:
JSON like:
```javascript
{
"status":"success" || "failure",
"message":"failure message if failure, not present if success"
"messages":list of json-objects of messages
}
```
