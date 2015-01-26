#Xbox Controller Inteface API

Wiki of usage and `xbox-controller-node` events

```javascript
var xbox = require('xbox-controller-node');
```

###xbox.configure();
- This will launch a server page on browser to you configure your controller. The page will be available on http://localhost:3000.

###xbox.listHIDDevices();
- List all HID devices connected in your computer.

###xbox.CreateController(HIDInfo);
- Try to create another `xbox-controller-node` with the passed HIDInfo configs.

##Events

###Event: "a"
Fire when the `a` button is pressed

###Event: "b"
Fire when the `b` button is pressed

###Event: "x"
Fire when the `x` button is pressed

###Event: "y"
Fire when the `y` button is pressed

###Event: "rb"
Fire when the `rb` button is pressed

###Event: "lb"
Fire when the `lb` button lb pressed

###Event: "start"
Fire when the `start` button is pressed

###Event: "select"
Fire when the `select` button is pressed

###Event: "up"
Fire when the `up` button is pressed

###Event: "down"
Fire when the `down` button is pressed

###Event: "left"
Fire when the `left` button is pressed

###Event: "right"
Fire when the `right` button is pressed

###Event: "upright"
Fire when the `upright` buttons combination is pressed

###Event: "upleft"
Fire when the `upleft` buttons combination is pressed

###Event: "downright"
Fire when the `downright` buttons combination is pressed

###Event: "downleft"
Fire when the `downleft` buttons combination is pressed

###Event: "leftstickpress"
Fire when the `leftstick` button is pressed

###Event: "rightstickpress"
Fire when the `rightstick` button is pressed

###Events: "[button]:none"
Fire to all buttons that was not pressed. Can be used to control the release event of a button

##Events usage

```javascript
xbox.on('a', function () {
  console.log('[A] button press');
});

xbox.on('b', function () {
  console.log('[B] button press');
});

xbox.on('y', function () {
  console.log('[Y] button press');
});

xbox.on('x', function () {
  console.log('[X] button press');
});

xbox.on('rb', function () {
  console.log('[RB] button press');
});

xbox.on('lb', function () {
  console.log('[LB] button press');
});

xbox.on('start', function () {
  console.log('[Start] button press');
});

xbox.on('select', function () {
  console.log('[Select] button press');
});

xbox.on('up', function () {
  console.log('[UP] button press');
});

xbox.on('down', function () {
  console.log('[DOWN] button press');
});

xbox.on('left', function () {
  console.log('[LEFT] button press');
});

xbox.on('right', function () {
  console.log('[RIGHT] button press');
});

xbox.on('upright', function () {
  console.log('[UPRIGHT] buttons combination press');
});

xbox.on('upleft', function () {
  console.log('[UPLEFT] buttons combination press');
});

xbox.on('downright', function () {
  console.log('[DOWNRIGHT] buttons combination press');
});

xbox.on('downleft', function () {
  console.log('[DOWNLEFT] buttons combination press');
});

xbox.on('leftstickpress', function () {
  console.log('[LEFTSTICK] button press');
});

xbox.on('rightstickpress', function () {
  console.log('[RIGHTSTICK] button press');
});
```