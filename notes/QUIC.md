a general purpose [[Transport layer|transport layer]] [[Communication protocol|network protocol]] that improves performance of connection oriented web applications that relied on [[Transmission Control Protocol (TCP)|TCP]] connections. 

it established a number of [[Multiplexing|multiplexed]] connections between two endpoints using [[User Datagram Protocol (UDP)|UDP]] and it is designed to obsolete TCP at the transport layer for applications.

TCP aims to provide an interface for sending streams of data between two endpoints. data is sent to the TCP system, which ensures it reaches the other end in the exact same form; if any discrepancies occur, the connection will signal an error condition. to do this, TCP breaks up the data into [[Network packet|packets]] and adds small amounts of data to each packet. the additional data acts as a sequence number to catch packets coming out of order or dropped packets, and a [[Checksum|checksum]] that allows the errors within the packet data to be detected.

when either problem occurs, TCP uses an [[Automatic Repeat Request (ARQ)|automatic repeat request (ARQ)]] to ask the sender to re-send the lost/damaged packets. this may cause long load times or errors, for example say a single error occurs while downloading the GIF image used for a favicon, the rest of the page wont load this is called [[Head-of-line blocking|head-of-line blocking]]

