Fires on every packet receive or send involving an unidentifiable packet. In many cases this means Machina treated it incorrectly, but in many other cases this means that the IPC opcode hasn't yet been added to the dictionary. If the IPC opcode is not 0 and is not an outrageously high number (more than 1000?), please open an issue so that the packet can be investigated.

***

See [`raw`](https://github.com/karashiiro/node-machina-ffxiv/wiki/Event:-raw) for packet information. `unknown` packets will never contain the optional properties.