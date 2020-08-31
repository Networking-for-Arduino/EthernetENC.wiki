
EthernetENC collects in the memory of the ENC the data send with EthernetClient. By default a packet can have 512 bytes of data. The packet is sent as soon it is full and more data should be send. To send the last packet the connection must be stopped or function flush() must be called. flush() does nothing if there are no data to send.

For compatibility with sketches which don't use flush(), the library calls flush() if the sketch calls available() and it would return 0 or if the sketch calls read() and there are no data. The idea is that the sketch didn't sent all the data but already waits for a response.

For EthernetUDP flush() is not implemented because the message is sent with endPacket().

Even the library buffers the data to be send over the network, it is recommended to use a small buffer to print data to EthernetClient or EthernetUdp. It optimizes the transfer over SPI to ENC memory. You can use BufferedPrint from StreamLib for this buffering.

Note:

Some older libraries including UIPEthernet still implement flush() as reading data without storing or they discard already stored data, because in Arduino world there was a confusion about the flush() function. Before Arduino 1.0 flush() should discard the input. The flush() dilemma is long resolved and in Arduino core classes the flush() method is declared in Print class which is the Arduino standard interface for output streams. 

This is because already many decades is the flush() function in C, C++, Java used in conjunction with output buffering. To not to send every small piece of data over a connection with overhead of protocol bytes like network protocols (TCP, UDP) or IC communication protocol (I2C, SPI) we need buffering. Data are collected until the buffer is full and then the collected data are send and the buffer is ready for next bytes. And the flush() functions sends the buffer even if it is not full, but we do not have more data. So buffering without the right flush() function is not possible and many arduino libraries suffer of slow communication because the authors didn't use buffering. 


