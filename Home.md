Welcome to the network wiki! This will expand, but for now, some FAQs

# Slow Internet (Housewide)
This is when you CAN connect to the internet and load pages, but they're slow. If there's NO connection to the internet, different steps are needed.
1. Install [speedtest-cil](https://github.com/sivel/speedtest-cli) on your laptop and anything else you're testing from
2. Run `speedtest-cli` and keep track of results at various points in the network, to narrow down where the issue is. Make a table.

    a. Connected on wifi

    b. Connected by ethernet port in someone's room (or by ssh to a connected server - `toadserver` at Kingman or `server3` at Cloyne)

    c. Connected by ethernet to the switch (the nearest one - Kingman or wherever the issue is Cloyne). Note: Kingman does not currently have its own router, because we got to this step and found that the router was causing a 3x slowdown. 

    d. If you're at Kingman: Repeat a-c but at Cloyne. If this makes the difference, it's probably the Kingman-Cloyne antenna - try power cycling it (unplug for 30 seconds/plug it back in).

    e. Connected by Ethernet to the router (at Cloyne) - e.g. ssh to `server3` and run it from there so you don't have to physically move
3. Debug the link where the speed changed a lot.

Kingman: see https://github.com/cloyne/network/issues/118