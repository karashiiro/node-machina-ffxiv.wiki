Creates a new instance of the wrapper. This should only be called once, if possible.
# Usage
```
const Machina = new MachinaFFXIV([options]);
```
`options` is an optional object parameter containing the following properties:
* `monitorType`
    - This should either be disincluded or set to `"WinPCap"`. If you set this to `"WinPCap"`, please add the corresponding DLL to the MachinaWrapper folder in your installation.
* `pid`
    - This should either be disincluded or set to your FFXIV process ID. This is only necessary if you are multiboxing the game.
* `ip`
    - This should either be disincluded or set to the IP address the game is running on. This is almost never useful and is only provided for full coverage of the base library.
* `useSocketFilter`
    - This should either be disincluded or set to `true`. This specifies whether to start data capture as connections are detected within the target process, or monitor the primary interface for the process and capture all data sent/received on that interface and filter it. The new behavior may cause some data to be lost on connection startup, but significantly reduces the filtering overhead caused by other traffic on the network interface.<sup>[1](https://github.com/ravahn/machina/blob/master/Machina/TCPNetworkMonitor.cs)</sup>