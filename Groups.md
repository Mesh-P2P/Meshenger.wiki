# Groups
### Information known about the nodes
- all
  - UUID
  - Public key
- contacts
  - distance to the other nodes

the information is exchanged via config messages

### Message distribution

```javascript
{
 group,
 sendTo: an array with the UUIDs of the nodes to relay the message to,
 message
}
```

The receiving node will send the message to everyone in sendTo.