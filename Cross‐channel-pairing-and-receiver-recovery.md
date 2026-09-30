## Cross-channel pairing and receiver recovery

Unpaired trackers perform the existing pairing handshake across supported RF
channels. Enable pairing on the intended receiver; there is no need to manually
align channels first. The search tries home, preferred channels, then every
remaining channel from 0 through 100, including odd channels.

A paired tracker keeps its saved receiver identity when the receiver moves or
reboots. Three failed PINGs or 4.5 seconds without its own matching PONG starts
channel search on that receiver's private address. Candidate dwell is
240–300 ms, with jittered probes. Search channels are temporary: only a response
with the local tracker ID and exact outstanding counter can confirm a channel.
A fresh NORMAL response and valid TDMA configuration are required before
ordinary data resumes. Other trackers' shared-pipe responses cannot end search.

The confirmed physical channel is saved without clearing pairing. Channel zero
retains its explicit storage encoding rather than being confused with the
default sentinel. Lost-link shutdown accounting remains active during search.
OTA activity, pending OTA reception and suppression defer the scan; radio
writers and lifecycle changes share admission control.

Raw and batch data collection still stop after a connection error persists for
more than 60 seconds, including during channel search. This clears the collection
test mode so ordinary lost-link shutdown can proceed; a recovered connection
resets the cleanup deadline. A standalone test session is not stopped by this
collection-specific cleanup.

With matching updated receiver firmware, `send all channel <0-100>` announces
a move for three seconds and then commits the receiver, without waiting for
offline trackers. A tracker that slept through the announcement searches when
it returns. Update trackers before enabling receiver automatic avoidance;
older firmware has no cross-channel recovery.
