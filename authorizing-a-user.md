There are two ways basically:

## 1. with a socket.io middleware
In this case, you have to send authorisation information on connecting within a handshake.
If you posses the info as you app starts, it might be a good idea to use this.
```javascript
MRbackend = MR({url: ...,  hs: {query: 'nick=testUser&password=123'})
//as soon as socket connects you should be authorized(that is if you have proper middleware on the backend)
```
## 2. with a method on MR client `authorize()`
If your user needs to register first, then you need to defer calling authorization. For these usecases we have `authorize()` method on instance of MR that you get by calling
```javascript
MRbackend = MR({url: ...})
// authorized with user priviliges 0
MRbackend.authorize({nick: "testUser", password: "123"}).then(()=>{
  // authorized with user priviliges 0
})
```