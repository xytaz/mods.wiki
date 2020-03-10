**Content**

- [Serving locally](#serving-locally)
- [Special scripts](#special-scripts)
- [Troubleshooting](#troubleshooting)

===

> **Note** This is a lower-level guide on how to run `mods` locally. [`mods` CE](https://github.com/fabfoundation/mods) has some handy scripts to automate the process, which you can find details on in the main README of the repo.

You can always use the hosted instance of [`mods` CBA](http://mods.cba.mit.edu) or [`mods` CE](https://fabfoundation.github.io/mods/). However, you may want to consider setting up a local instance if you plan to:

1. Connect `mods` to machines connected to your computer (e.g. CNC mill or laser cutter).
2. Modify modules beyond simple code adjustments.

### Serving locally

Setting up a local instance is straightforward:

1. Install [node.js](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). If you already have it installed, make sure it is a relatively recent version.

2. Install the following npm packages. The `-g` flag installs the package globally, meaning it can be accessed from any node script or even run independently in the terminal.

    1. Simple HTTP server, to serve `mods`.
    ```
    sudo npm install -g http-server
    ```

    2. (Optional) Serial port + websockets, to connect to machines.
    ```
    sudo npm install -g serialport ws
    ```

3. Clone the `mods` repository.
```
# CBA
git clone https://gitlab.cba.mit.edu/pub/mods.git
## OR
git clone ssh://git@gitlab.cba.mit.edu:846/pub/mods.git

# CE
git clone https://github.com/fabfoundation/mods.git
## OR
git clone git@github.com:fabfoundation/mods.git
```

4. Navigate to the root of the `mods` repo just cloned and start the "main" server.
```
cd mods
http-server
```
Open a browser tab and go to `127.0.0.1:8080`, which is the same as `http://localhost:8080`, to connect to the server that you just started. _Congrats!_

### Special scripts

If you wish to connect to a machine, you can start other servers located in `mods/js`. For example, if you are in the root of the `mods` repository, run:
```
cd js
node printserver.js
# OR 
node serialserver.js ::ffff:127.0.0.1 1234
# OR similar scripts
```
See _[Practical Applications](Practical-Applications)_ for more details.

### Troubleshooting

- **node.js issues**

    - Getting `SyntaxError: Unexpected token ...` when trying to run a `mods` server.
        - [Update node](https://github.com/tj/n) to a newer version.
    - Error: `The module ... was compiled against a different Node.js version`
        - `npm rebuild` OR `npm remove serialport -g` then `npm install serialport -g`.
        - Try with and without `sudo`.
        - `npm` got itself confused by somehow changing its default global package directory from `/usr/lib` to `/usr/local/lib`. Fix by: `npm config set prefix '/usr'`.

- **`mods` connection debugging**

    - Set correct serial port permission (do this each time you reboot the machine): `chmod a+rwx /dev/ttyUSB0`.

    - Start serialserver in the terminal so you can see the logs as it tries to connect.  navigate to the mods/js folder in the terminal (probably use `cd ~/mods/js`) and type: `node serialserver.js ::ffff:127.0.0.1 1234`.

    - Check serialserver is running with: `ps aux | grep node`.

- **Common issues**

    1. **_Help! My SRM-20 won't work!_** You  must use deviceserver.js rather than printserver.js to connect to the machine.  Note: the start_mods_server script by default uses printserver.
    2. **_Argg... why do I need to reset permissions on /dev/usb/lp0 every restart?_**  You can use `sudo add_user username lp` and `sudo add_user username lpadmin` to make persistent permissions.
    3. **_Why is my web socket connection refused when the addresses are the same?_** This can happen due to a difference between IPV4 and IPV6 addresses.  In your start mods server script, try changing 127.0.0.1 to ::ffff:127.0.0.1 and see if it helps.
    4. **_Why is my address in use?_** You must run stop_mods_server to free the address.  The IPV4 vs. IPV6 issue can confuse the server, but you can always restart your machine to free all addresses.