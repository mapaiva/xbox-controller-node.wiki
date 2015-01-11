#Xbox Controller Configuration Guide
Wiki of `xbox-controller-node` configuration and parametrization.

## Configuration
If the button commands coming wrong you can configure your own controller interface.

```javascript
var xbox = require('xbox-controller-node');

xbox.configure();
```
This will launch a server page on browser to you configure your controller. The page will be available on `http://localhost:3000`.

The configuration is very simple. Just click on any box and hold the correspondent button until the box lose focus. After all boxes filled click on "Save configuration" and it's done. Just restart your application and now your config is active.

If you connect your xbox controller and the interface not recognize then or on config page you press the buttons and anyone command is send see the Parametrization steps.

##Parametriation
If you connect your xbox controller and even this have a
```bash
Error: Xbox controller not found
``` 
or on config page anyone commands is send, you can parametrizate your Xbox Controller Interface using the constructor [`CreateController(HIDInfo)`](https://github.com/mapaiva/xbox-controller-node/wiki#xboxcreatecontrollerhidinfo).

###Find your controller
`xbox-controller-node` use `node-hid` to recive the controller data and emit it in events. `node-hid` is a interface to access USB HID devices build on Nodejs. Read more aboud [node-hid](https://github.com/node-hid/node-hid).

`xbox-controller-node` use the HID **product** name to find you controller.

```javascript
var xbox = require('../lib/xbox-controller');

xbox.listHIDDevices();
```

This method will list all HID devices connected in your computer. The return of this will be like:

```bash
[{ vendorId: 1118,
    productId: 673,
    path: '\\\\?\\hid#vid_045e&pid_02a1&ig_00#7&1e27c39e&0&0000#{4d1e55b2-f16f-1
1cf-88cb-001111000030}',
    product: 'Controller (Xbox 360 Wireless Receiver for Windows)',
    release: 0,
    interface: -1,
    usagePage: 1,
    usage: 5 },
  { vendorId: 1118,
    productId: 1970,
    path: '\\\\?\\hid#vid_045e&pid_07b2&mi_02&col02#8&173ae064&0&0001#{4d1e55b2-
f16f-11cf-88cb-001111000030}',
    manufacturer: '',
    product: '',
    release: 1796,
    interface: 2,
    usagePage: 12,
    usage: 1 }]
```

For patthern the keyword to find a Xbox controller is **controller**. So, the example controller is finded whit no problems. If you controller is not finded you can use a constructor passing the product name as a parameter.

```javascript
var xbox = require('../lib/xbox-controller');

var customXbox = xbox.CreateController({
  product: 'Xbox'
});
```

Try to run the `customXbox.configure()` and repair if the buttons commands are coming. If don´t you will have to parametrizate the buffer blocks of your controller.

###Parametrizate buffer blocks

A HID device send a Buffer data. But what is that? *"A Buffer is similar to an array of integers but corresponds to a raw memory allocation outside the V8 heap"*. See the complete [Buffer documentation](http://nodejs.org/api/buffer.html#buffer_buffer).

So if you are not reciving data on config page probably the collumns "blocks" analized are wrong. For patthern the block for direcinal buttons (up, down, left) is **11** and the control buttons (a, b, rb, start) is **10**.

```javascript
var xbox = require('../lib/xbox-controller');

var customXbox = xbox.CreateController({
  product: 'Xbox'
});

customXbox.HIDController.on('data', function (data) {
  console.log(data);
});
```

This code event will listen any data send by the controller and log it. Analize wath collumn "block" change when you press each group of buttons. If the collumns was diferents change it in the contructor of your custom xbox controller config.

```javascript
var xbox = require('../lib/xbox-controller');

var customXbox = xbox.CreateController({
  product: 'Xbox',
  config: {
    controlBtnsBlock: 9,
    directionalBtnsBlock: 4
  }
});
```

After this, run the `configure()` method to customize your Interface. See the Conguration steps