# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

Repository owner: adamc27.

Command:

python3 ~/csc4200-course/project/pa2/etpt_relay.py --show-profile adamc27

Output:

profile for adamc27: one-way delay 25 ms, bottleneck rate 2000 kbit/s, queue 100 datagrams, seed 1468830459

make measure recorded commit 830f84aa959c71b569134575841f61af6b28cfaf. It completed the full 72 runs for 262144-byte files, and every run delivered the file intact. One interesting thing was that window 128 caused forward queue drops and retransmissions even at configured loss 0%.

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms: 25.00         # one-way delay d from your profile, ms
profile_rate_kbps: 2000.00      # bottleneck rate R from your profile, kbit/s
d_trans_ms: 4.16               # transmission delay of one full segment, L/R, ms
sw_predicted_kbps: 151.26      # predicted stop-and-wait goodput, kbit/s
w_fill_segments: 13.02         # window that just fills the link, segments
sw_measured_kbps: 97.80        # median goodput at W = 1, loss 0, from your CSV
plateau_kbps: 1876.10          # highest median goodput at loss 0, from your CSV
plateau_window: 32            # the W at which it occurred (on a tie, the smaller W)
```

## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_

The SYN, corresponding ACK, and first data segment were identified as frames 1, 2, and 3 in the capture

```
Field    Frame 1 (SYN)    Frame 2 (ACK)    Frame 3(DATA)
---------------------------------------------------------
Version  1                1                1
Flags    0x01             0x02             0x02
Reserved 0                0                0
Sequence 0                1                1
ACK      0                1                1
Length   0                0                1024
Checksum 0xfefe           0xfefb           0x0428
```

To verify the checksum of frame 3, the checksum field was set to zero and the header was divided into eight 16 bit words.

Header sum:

```
0x0102 + 0x0000 + 0x0000 + 0x0001 + 0x0000 + 0x0001 + 0x0400 + 0x0000 = 0x0504
```

Combining the header and payload sums:

```
0x0504 + 0xfbd7
```

Taking the one's complement of 0xfbd7 gives 0x0428 which matches the checksum listed in Frame 3 (DATA) in the above table.

Although UDP provides its own checksum, the relay operates at the application level and can corrupt the ETP-T segment
before transmitting it in a new UDP datagram. The new UDP checksum can still be valid even though the ETP-T data has been
corrupted. The ETPT checksum provides end-to-end corruption detection.

## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_

```
| W | Predicted (kbps) | Measured (kbps) |
|---|---|---|
| 1 | 151.26 | 97.8 |
| 2 | 302.52 | 163.0 |
| 4 | 605.04 | 374.5 |
| 8 | 1210.08 | 970.3 |
| 16 | 1969.23 | 1841.9 |
| 32 | 1969.23 | 1876.1 |
| 64 | 1969.23 | 1875.7 |
| 128 | 1969.23 | 702.9 |
```

Under 0% packet loss, measured goodput increased from 97.8 kbit/s at W = 1 to 1841.9 kbit/s at W = 16.
Although measured values ended up below the values that were predicted, both ended up following an upward trend.
The calculated window needed to fill the link was 13.02 segments, which aligns with the observed plateau between
W = 16 and W=64. The goodput peaked at 1876.1 kbit/s at W = 32. The peak goodput reached 93.81% the bottleneck rate
and 95.27% of the theoretical file data capacity. The reason for this is most likely due to processing delays and
retransmissions. At W = 128 goodput dropped to 702.9 kbit/s, likely due to queue overflow and Go-Back-N retransmissions.

## Q3. Stop-and-wait

_Compare sw_measured_kbps with sw_predicted_kbps. Account for the difference:
what does the formula leave out that your real system does?_

The measured goodput was 97.8 kbit/s while the predicted goodput was 151.26 kbit/s, which is around 35.34% below the prediction.
The formula accounts for propagation and data transmission delays but doesn't necessarily account for ACK transmissions, processing time,
and operating system scheduling delays, all of which can reduce the measured goodput.

## Q4. Loss, Go-Back-N and the queue

_How do 1% and 5% loss change goodput at small and large windows? Why does
Go-Back-N suffer more at large windows? Look at W = 128: what happened even at
loss 0? Use the fwd_dropped_queue and retransmissions columns, and say what a
sender would need to do to avoid it._

```
| Trial | Retransmissions | Queue drops |
|---|---|---|
| 1 | 181 | 52 |
| 2 | 183 | 53 |
| 3 | 181 | 52 |
```

Packet loss had a greater impact on larger windows. At W = 32, goodput decreased from 1876.1 kbit/s with 0% loss
to 1198.6 kbit/s with 1% loss and 216.9 kbit/s with 5% loss. Larger windows suffer more under Go-Back-N because
a timeout is going to cause outstanding segments to be retransmitted, wasting bandwidth. At W = 128, goodput decreased
despite having 0% configured loss. The 3 trials ended up recording 52-53 queue drops and 181-183 retransmissions, confirming
queue overflow. The sender could reduce the problem by implementing congestion control or pacing transmissions.

## Q5. The timer

_Using the srtt_ms and rto_ms columns, explain how your RTO relates to your round
trip at small windows and at W = 64, and why it changed. What does Karn's rule
protect against? What would happen in your profile with a fixed RTO of 20 ms,
and with a fixed RTO of 2 s?_

```
| Window | SRTT (ms) | RTO (ms) |
|---|---|---|
| 1 | 87.7 | 254.4 |
| 64 | 241.7 | 440.9 |
```

At W = 1, the SRTT was 87.7 ms and the RTO was 254.4 ms. At W = 64, they both increased to 241.7 ms and 440.9 ms respectively.
Larger windows increase queueing delays, which likely explains the increased RTT and RTO. Karn's rule protects against inaccurate
RTT measurements by excluding the retransmitted segments from RTT sampling. A fixed RTO of 20 ms would cause premature timeouts and unnecessary
retransmissions, while a fixed RTO of 2 seconds would delay recovery from packet loss and will reduce goodput.
