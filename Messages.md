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