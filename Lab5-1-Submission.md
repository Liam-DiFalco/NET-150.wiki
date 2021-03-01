[Lab5-1 Submission ](https://docs.google.com/document/d/1QQGTekxXntX_xId0vKthFzr0cz8rwLC0fnHtpR8LfmM/edit?usp=sharing)

## Cisco Commands
[[Cisco/CLI Commands]]

## Questions

* **How did you connect to the edge router?**:I found the correct router with enough ports for all three Workstations and allows me to edit its default gateway. Then is had to use the CLI to turn on each individual port.
* **How did you configure the interfaces on your edge router?**: I use the GUI config tab to set up the correct default gateway for each workstation, then use the CLI and enable the no shut command to enable each port. On one of my first attempts I used a router where I had to put fast ethernet ports onto the device that were not originally on the router, but this did not let me change the gateway for each device. 
* **How do you use a sniffer in Packet Tracer?**: Go to the end devices tab in the bottom right, grab 2 different sniffers from the far right, break the connection between the router and the workstation you want to sniff, then use a copper straight though cable to connect the workstation to Eth0 on the Sniffer, then place the other sniffer in line of the router connect Eth0 of that sniffer to the Workstation was connected too on the router. Then use a copper cross over to connect the two sniffers together.