Router(config)# ip route [destination_network] [subnet_mask] [next-hop_IP | exit_interface] 
destination_network: (The subnet you want to reach (e.g., 192.168.20.0).

subnet_mask: The mask of the destination network (e.g., 255.255.255.0 or /24).

next-hop_IP: The IP address of the neighboring router that knows the path to the destination.

exit_interface: The router’s own interface used to send traffic (e.g., Serial0/0/0).

Router# show ip route  
   - Shows info about connected networks and the hops that the router will make and that have been set up.