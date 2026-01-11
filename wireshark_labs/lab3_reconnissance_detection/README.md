# Lab 3: Reconnaissance Detection

## Objective
Detect reconnaissance activity using TCP flag analysis.

## Filters Used
- tcp.flags.syn == 1 && tcp.flags.ack == 0

## Key Observations
- Repeated SYN packets targeting port 22
- Source and destination IPs identified
- No session establishment observed

## Conclusion
SYN-only traffic patterns indicate scanning or probing activity prior to authenticated access.
