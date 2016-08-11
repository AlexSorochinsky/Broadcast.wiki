Welcome to the Broadcast wiki!

Typical usage:

`Broadcast.on("My Event Name", function() {`
  `console.log("My Event Name subscriber 1");`
`}, this);`

`Broadcast.call("My Event Name");`

`Broadcast.off("My Event Name", this);`

"this" param works like both context for anonymous function and marker for unsubscribe (off) method. So, you do not need have link to the anonymous function for unsubscribe, only specify "this" as second parameter.

Additional usage:

Subscribe on many events:

`Broadcast.on(["My Event Name", "My Event Name 2"], function() {}, this);` 

Call subscribe function once in specified time range, next calls will be ignored.

`Broadcast.on("My Event Name", function() {}, this, {times: 100});` 

Call subscribers with a delay.

`Broadcast.call("My Event Name", {delay: 500});`

Unsubscribe many events.

`Broadcast.off(["My Event Name", "My Event Name 2"], this);`

