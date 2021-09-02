## Messages

```javascript
{
 type: type.subtype.subsubtype,
 time: unixTimestamp,
 body,
 index,
 hash: hash of previous message,
}
```
Standard types:
- text
- file
- file.image
- file.audio
- file.video
- read
- delete
- config

### Texts are sent as follows:
body: markdown text

### Read messages are sent as follows:
body: index of the read message

### Delete messages are sent as follows:
body: index of the message to be deleted

### Config messages are sent as follows:
body: a json-object containing the changed prefrences

upon receiving, if the sender is authorized to delete the message, the node deletes that message

### Files are sent as follows:
1. the sender sends a file message with the body:
  ```javascript
  {
   filename,
   hash,
   size
  } 
  ```
2. when a node has the file it sends the following to its contacts in the group:
 ```javascript
 {
  type: fileAvailable,
  index: index of the file now available
 }
 ```
3. the receiver sends:
 ```javascript
 {
  type: reciveFile,
  index: index of the file to be sent
 }
 ```
4. the sender sends:
 ```javascript
 {
  type: sendFile,
  index: index of the file being sent,
  length
 }
 ```
 followed by the file

### Collisions
if two messages come in with the same index and their index is the highest existing, the message with the lower timestamp(it can't be lower than the previous) is saved and the other is discarded

### Keeping the messages the same on all nodes
if a node sends a message with a lower index than the most recent or asks to be updated, the receiver will send it all messages with index >= the index of the sent message as follows:
```javascript
{
 type: messages,
 messages: array of messages
}
```