The EthernetENC library has some settings to balance performance and memory usage. This settings are in `utility/fileuipethernet-conf.h` file or can be specified as -D parameters for compilation.

`UIP_CONF_MAX_CONNECTIONS` is a maximum number of connected EthernetClient connections. The default value is 4.

`UIP_SOCKET_NUMPACKETS` is count of packet buffers for EthernetClient. Default is 3. It applies for transmit and receive packets. For received packets the packet over `UIP_SOCKET_NUMPACKETS` can't be received (TCP will try to deliver it again). For sent packets if the ENC28J60 has problems to send the packets it will be not possible to write more data. The default packet size is set to 512 bytes. The `UIP_SOCKET_NUMPACKETS * 2` is multiplied with `UIP_CONF_MAX_CONNECTIONS` for the size of the memory pool control array, which is the largest variable in the library. One item of the array has 5 bytes.

`UIP_CONF_UDP` can save 4 kB of flash memory id set to 0. It disables UDP support. Services relaying on UDP (DHCP, DNS) can't be used then. UDP is enabled by default.

`UIP_CONF_UDP_CONNS` The maximum amount of concurrent UDP connections. It is set to 4. The memory pool control array has 3 items per connection.

`UIP_ATTEMPTS_ON_WRITE` is the count of attempts on write before returning number of bytes sent so far set to -1 to block until connection is closed by timeout. Default is -1.

`UIP_CONNECT_TIMEOUT` is the timeout after which EthernetClient.connect gives up. The timeout is specified in seconds. If set to a number <= 0 connect will timeout when uIP does (which might be longer than you expect...). In EthernetENC it is set to 5 seconds.

`UIP_PERIODIC_TIMER` periodic timer for uip (in ms). In EthernetENC it is set to 100 milliseconds.

`UIP_CLIENT_TIMER` timer to poll EthernetClient for data to send. Set to -1 to disable fast polling and rely on periodic only. Default is 10 milliseconds.

Arduino IDE doesn't have the possibility to set defines for a sketch (For example Sloeber has it). As some workaround to set the defines for different boards for Arduino IDE, you can create a file boards.local.txt next to boards.txt file in hardware package. Set build.extra_flags for individual boards. For example for Mega you can add to boards.local.txt this line with -D options to define the macros:

`mega.build.extra_flags= -DUIP_CONF_MAX_CONNECTIONS=6 -DUIP_CONNECT_TIMEOUT=3`

