# slipstream

Keeps the machine you're using fast by running heavy work on your other machines.

**Status:** just started, nothing to use yet.

## Plan

- One command sends a build or test run to another machine and shows its output live.
- The best machine is chosen by estimated finish time, from its free memory, CPU speed and current load.
- Desktops only take work while idle. When their owner comes back, jobs are frozen at once, then restarted elsewhere.
- Some machines, such as a small laptop, only ever send work.
