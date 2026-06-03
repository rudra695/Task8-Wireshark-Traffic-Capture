# Task 8: Capture Network Traffic with Wireshark

## Objective

Capture and analyze network traffic using Wireshark.

## Tool Used

* Wireshark
* TShark (Command Line)

## Procedure

1. Installed Wireshark and Npcap.

2. Listed available interfaces using:

   tshark -D

3. Started packet capture:

   tshark -i 2 -w wireshark_capture.pcap

4. Generated network traffic by visiting:

   http://neverssl.com

5. Stopped capture using Ctrl+C.

6. Opened the capture file in Wireshark.

7. Applied HTTP filter:

   http

## Analysis

The captured packets contained:

* HTTP GET requests
* HTTP responses
* Source and destination IP addresses
* Protocol information

## Findings

* HTTP traffic is transmitted without encryption.
* Packet headers reveal source and destination information.
* Wireshark helps analyze network communication and troubleshoot issues.

## Files Included

* wireshark_capture.pcap
* Screenshots of packet capture and HTTP filtering

## Conclusion

Successfully captured and analyzed network traffic using Wireshark and TShark.
