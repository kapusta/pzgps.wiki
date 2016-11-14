### Repo
* This repo is probably a candidate for managing the FE packages with [Lerna](https://github.com/lerna/lerna)

### Front End
* Make the ReactJS UI fully functional
 - view switching on button clicks
 - Will need [a router](https://github.com/reactjs/react-router-tutorial) eventually
* Make a Vue.js FE
* Make an AngularJS 2 FE
* Make a Preact FE

### WebSocket
* [react websocket](https://www.npmjs.com/package/react-websocket) or [socket.io client](https://www.npmjs.com/package/socket.io-client)
* [socket.io client docs](http://socket.io/docs/client-api/)
* [Implementing Socket.io with ReactJS ES6](http://stackoverflow.com/a/34504746)

### Back End
* Add support for pushing locations to persistent storage on command from the UI
 - POST the JSON to a Lambda that annotates it (timestamp) and push into Dynamo(?)
* Figure out a command schema/protocol for communication with the FEs

### Hardware
* Add a real physical button to push current location to persistent storage