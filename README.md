# Beacon Watchdog Heartbeats

Published tutorial for RustChain bounty #160.

Live page:
https://srescudero.github.io/beacon-watchdog-heartbeats/

RSS:
https://srescudero.github.io/beacon-watchdog-heartbeats/rss.xml

Source includes:
- `index.html`: published article
- `rss.xml`: feed entry for discoverability
- `examples/beacon_loopback_check.py`: runnable Beacon CLI smoke test

Validation:

```bash
python3 -m py_compile examples/beacon_loopback_check.py
python3 examples/beacon_loopback_check.py
```

