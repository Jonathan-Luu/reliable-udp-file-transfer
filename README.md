# reliable-udp-file-transfer  
A Java-based reliable file-transfer system built over UDP with sliding windows, cumulative acknowledgments, retransmissions, congestion control, and a network-condition simulator.  
CSC 138 Project 2  
  
I implemented sender.java with the following methods: sendStep(), fillWindow(), handleAck(), handleAdvancingAck(), handleDuplicateAck(), handleTimeout(), applyAckCredits(), and updateRtt().  
The rest of the files were provided by the project scaffolding.  
This project implements reliable file transfer across an unreliable UDP network. The sender divides files into segments and uses sequence numbers, cumulative ACKs, RTT-based timers, timeout recovery, fast retransmission, congestion windows, and flow control to ensure delivery. The receiver validates, reassembles, and verifies transfers using checksums, while the proxy simulates packet loss, delay, jitter, reordering, and bandwidth limits to test the protocol under realistic network conditions.  
  
__Terminal 1: receiver__  
`mkdir -p output`  
`java --source 21 receiver.java 11001 output`  
  
__Terminal 2: proxy (after RECEIVER_READY)__  
`java --source 21 proxy.java --listen-port 12001 \`  
`  --receiver-host localhost --receiver-port 11001 --delay-ms 15`  
  
__Terminal 3: completed sender (after PROXY_READY)__  
`java --source 21 sender.java localhost 12001 sample.bin \`  
`  --transfer-id demo-1 --max-window 8`  
  
__After RECEIVER_COMPLETE, compare the files__  
`cmp sample.bin output/demo-1.received`  
  
__Single terminal__  
`MAX_WINDOW=4 bash test-transfer.sh medium.bin --delay-ms 15 --drop-ack-once` 1  
