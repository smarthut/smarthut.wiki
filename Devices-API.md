This is a draft of SmartHut's devices API. There only 2 devices are available right now:

  * [smarthut/laurent112](https://github.com/smarthut/laurent112]
  * [smarthut/megad328](https://github.com/smarthut/megad328]

All devices should support the same API.

Here is the list of proposed APIs:

    /      - display a time of the latest sensors fetching and array of all sockets
    /{id}  - display the socket#{id} data in format {"value": val, "error": "skip if no errors"}
    /ping  - verify that the device is alive. Reply "OK/BAD" or something similar
    /info  - output some usefull information (if any) about device, i.e. name, firmware etc.

This API may be changed in future.