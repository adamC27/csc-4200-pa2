# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

etpt.c encodes and decodes segments and computes checksums. transport_etpt.c implements the transport and calls UDP sockets. There isn't really one shared loop that waits for a datagram - instead, tp_connect, tp_send_all, tp_recv_exact, tp_accept, and tp_close have their own loops that wait through udp_recv. Each tp_conn stores send_base, send_next, and receieve_next with the window, SRTT, RTTVAR, and RTO estimates, receieve buffer, peer FIN state, peer address, socket, and stats.

## 2. Segments and the checksum

Basically, the header layout is !BBHIIHH which is version, flags, reserved, sequence, ACK, length, and checksum. The ! in !BBHIIHH means values with multiple bytes are stored in big-endian order. The encoder sets the checksum field to zero, calculates the checksum over the header and payload, then stores the result.
The decoder checks for a short datagram first, then verifies the checks, then checks the version and payload length.
For the first captured data segment, the header sum is 0x0504 and the folded payload sum is 0xf6d3. Together, they give 0xfbd7. The one's complement of 0xfbd7 is the transmitted checksum: 0x0428.

## 3. The sender: window, timer, Go-Back-N

The sender can have up to W segments waiting for ACKs and the timer starts when the first segment is waiting. When an ACK moves the window forward, the timer stops if nothing is left and restarts if there is a segment still waiting. Old or corrupt ACKs don't go through the window and are thrown out.


## 4. The retransmission timeout

We start at 0.5 seconds for RTO.
The first RTT sample sets SRTT to the sample and RTTVAR to half of it. Samples coming after update the estimates using alpha of 1/8 and beta of 1/4. RTO is SRTT + 4*RTTVAR. We clamp RTO between 0.1 and 2 seconds. An ACK provides a sample only when it moves the window forward and the segment was never retransmitted. Karn's rule states that retransmitted segments don't provide RTT samples because an ACK can't identify which copy it is acknowledging. RTO doubles on timeout (up to 2 seconds).

## 5. The receiver

Essentially the receiver accepts segments only when there sequence number matches the next expected sequence number. After accepting a segment, the receiver increments the its expected sequence number and then sends a cumulative ACK.
Duplicate and out-of-order segments get discarded then an ACK containing the current expected sequence number is returned. Out-of-order segments aren't buffered since Go-Back-N retransmits outstanding segments after a timeout. This simplifies receiver-side implementation and ensures in-order delivery.

## 6. Opening and closing

The sender transmits SYN 0 and waits for ACK 1. If either is lost the SYN is retransmitted after a timeout. Each endpoint sends a FIN during termination and retransmits it if unacknowledged. A two-second linger allows duplicate FINs to be acknowledged if the final ACK is lost. One weakness is that starting every connection sequence number 0 makes them predictable, allowing an attacker capable of spoofing the peer to inject forged segments or ACKs.

## 7. Toward the project

ETP-T supports reliable data transfer in both directions, which would include buffering incoming data while waiting for ACKs. Integration still requires testing PA1 requests and responses over ETP-T which includes error handling and connection termination. One thing PA1 assumes is that the TCP will reliably handle retransmissions automatically. This isn't the case with ETP-T as retransmissions, acknowledgements, and timeouts are managed by our transport implementation.

## 8. Testing

A 16 KB file with random data was manually transferred and I used cmp to verify that the file received matched the original. I also inspected the packet capture using Wireshark tools and verified the checksum of the first data segment. 
