#Xbox Controller Inteface API

Wiki of usage and `xbox-controler-node` events

```javascript
var xbox = require('xbox-controller-node');
```

###xbox.configure();
- This will launch a server page on browser to you configure your controller. The page will be available on http://localhost:3000.

##Events

###Event: "a"
Fire when the a button is pressed

###Event: "b"
Fire when the b button is pressed

###Event: "x"
Fire when the x button is pressed

###Event: "y"
Fire when the y button is pressed

###Event: "rb"
Fire when the rb button is pressed

###Event: "lb"
Fire when the a button lb pressed

###Event: "start"
Fire when the start button is pressed

###Event: "select"
Fire when the select button is pressed

###Event: "up"
Fire when the up button is pressed

###Event: "down"
Fire when the down button is pressed

###Event: "left"
Fire when the left button is pressed

###Event: "right"
Fire when the right button is pressed

###Event: "upright"
Fire when the upright buttons combination is pressed

###Event: "upleft"
Fire when the upleft buttons combination is pressed

###Event: "downright"
Fire when the downright buttons combination is pressed

###Event: "downleft"
Fire when the downleft buttons combination is pressed
