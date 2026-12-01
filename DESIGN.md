# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

_Which file holds the segment codec, which holds the transport, and what calls
what. Where is the one loop that waits for a datagram or a timer? Which state
does a connection keep for sending, and which for receiving?_

etpt.c encodes and decodes segments and computes checksums. transport_etpt.c implements the transport and calls UDP sockets. There isn't really one shared loop that waits for a datagram - instead, tp_connect, tp_send_all, tp_recv_exact, tp_accept, and tp_close have their own loops that wait through udp_recv. Each tp_conn stores send_base, send_next, and receieve_next with the window, SRTT, RTTVAR, and RTO estimates, receieve buffer, peer FIN state, peer address, socket, and stats.

## 2. Segments and the checksum

_How you build and check a segment. Where the checks of Specification §6.1
happen, and in what order. How you tested your checksum before you trusted it._

Basically, the header layout is !BBHIIHH which is version, flags, reserved, sequence, ACK, length, and checksum. The ! in !BBHIIHH means values with multiple bytes are stored in big-endian order. The encoder sets the checksum field to zero, calculates the checksum over the header and payload, then stores the result.
The decoder checks for a short datagram first, then verifies the checks, then checks the version and payload length.
For the first captured data segment, the header sum is 0x0504 and the folded payload sum is 0xf6d3. Together, they give 0xfbd7. The one's complement of 0xfbd7 is the transmitted checksum: 0x0428.

## 3. The sender: window, timer, Go-Back-N

_How the window opens and slides. When the timer starts, restarts and stops.
What exactly happens on a timeout. What happens to an ACK that is old, repeated
or corrupted._

The sender can have up to W segments waiting for ACKs and the timer starts when the first segment is waiting. When an ACK moves the window forward, the timer stops if nothing is left and restarts if there is a segment still waiting. Old or corrupt ACKs don't go through the window and are thrown out.


## 4. The retransmission timeout

_How you compute SRTT, RTTVAR and RTO. Which segments give RTT samples and which
do not (Karn), and how you know. How the RTO behaves after a timeout._

We start at 0.5 seconds for RTO.
The first RTT sample sets SRTT to the sample and RTTVAR to half of it. Samples coming after update the estimates using alpha of 1/8 and beta of 1/4. RTO is SRTT + 4*RTTVAR. We clamp RTO between 0.1 and 2 seconds. An ACK provides a sample only when it moves the window forward and the segment was never retransmitted. Karn's rule states that retransmitted segments don't provide RTT samples because an ACK can't identify which copy it is acknowledging. RTO doubles on timeout (up to 2 seconds).

## 5. The receiver

_In-order delivery, cumulative ACKs, and what you do with duplicates and
out-of-order segments (discard or buffer — say which, and why)._

## 6. Opening and closing

_SYN and its ACK; FIN in each direction; the linger. What goes wrong if a SYN,
a FIN or the last ACK is lost, and how your code copes. Name one weakness of
starting every connection at segment 0, and who could exploit it._

## 7. Toward the project

_In the project your PA1 ETP/1 client and server run over this transport. What
already works in both directions, and what you would still have to change? Name
one thing your PA1 code assumed about TCP that ETP-T does differently._

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._
