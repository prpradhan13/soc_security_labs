# Lab 2: SSH Traffic Analysis

## Objective
Analyze SSH traffic to identify authenticated remote access and understand the limitations of encrypted communication.

## Filters Used
- tcp.port == 22

## Key Observations
- SSHv2 session establishment observed
- Key exchange and encrypted packets identified
- Payload content not visible due to encryption

## Conclusion
Encrypted protocols conceal payload data but still expose connection metadata such as IP addresses, timing, and session behavior.
