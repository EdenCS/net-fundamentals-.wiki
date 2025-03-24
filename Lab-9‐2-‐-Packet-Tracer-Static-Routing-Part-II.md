Static routing isnt very difficult as long as you remember the layout and where things go 
Router(config)# ip route [destination_network] [subnet_mask] [next-hop_IP] destination_network
and this is what the layout looks like following this should make it easy to create static routing

ROUTER WEST 
ip route 154.103.20.0 255.255.255.128 192.168.0.2   
ip route 154.103.22.0 255.255.255.192 192.168.0.2   
Router East 
ip route 154.103.16.0 255.255.254.0 192.168.0.1
ip route 154.103.18.0 255.255.255.0 192.168.0.1
Using my last lab entry helped me a lot with coming up with the static routes. 
But they didn't all work the first time so I took more time and relooked at my work and fixed my mistake of missing the subnet mask