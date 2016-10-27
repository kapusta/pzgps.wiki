### Repo
* This repo is probably a candidate for managing the FE packages with [Lerna](https://github.com/lerna/lerna)

### Front End
* Make the ReactJS UI fully functional
 - view switching on button clicks
 - [react websocket](https://www.npmjs.com/package/react-websocket)
 - Will need [a router](https://github.com/reactjs/react-router-tutorial) eventually
* Make a Vue.js FE
* Make an AngularJS 2 FE

### Back End
* Add support for pushing locations to persistent storage on command from the UI
 - POST the JSON to a Lambda that annotates it (timestamp) and push into Dynamo(?)
* Figure out a command schema/protocal for communication with the FE

### Hardware
* Add a real physical button to push current location to persistent storage