# L6 Task 1: Latency Investigation and Correction

## Root Cause

The faulty configuration assigned priority 7 to the control thread
and priority 4 to the maintenance thread. In Zephyr, a smaller
numeric priority value represents a higher scheduling priority.
Therefore, maintenance had higher priority than control.

When a control event occurred, the maintenance thread could execute
its 45 ms busy-wait before the lower-priority control thread was
scheduled. This caused control processing to exceed its 10 ms deadline.

## Baseline Measurements

Configuration:
- CONTROL_PRIORITY = 7
- MAINTENANCE_PRIORITY = 4
- Deadline = 10 ms

Results:
- Samples: 640
- Minimum response: 40 ms
- Maximum response: 40 ms
- Mean response: 40.00 ms
- Deadline misses: observed

The baseline CTF trace shows CONTROL_READY for sequence 0 at 500 ms.
Maintenance then runs until 545 ms. Control executes afterward and
reports a response time of 40 ms.

## Correction

CONTROL_PRIORITY was changed from 7 to 3. MAINTENANCE_PRIORITY
remained 4.

Since priority 3 is higher than priority 4, control is scheduled
ahead of maintenance when it becomes ready.

## Corrected Measurements

Configuration:
- CONTROL_PRIORITY = 3
- MAINTENANCE_PRIORITY = 4
- Deadline = 10 ms

Results:
- Samples: 575
- Minimum response: 0 ms
- Maximum response: 0 ms
- Mean response: 0.00 ms
- Deadline misses: 0

The corrected CTF trace shows CONTROL_READY followed immediately
by the control thread switching in and CONTROL_COMPLETE with a
0 ms response. Maintenance executes after control completes.

The corrected kernel thread list confirms:
- control: priority 3
- maintenance: priority 4

## Conclusion

The latency problem was caused by incorrect relative thread
priorities. Raising the control thread's scheduling priority
eliminated the observed delay and deadline misses in the corrected run.
