1) How about adding test cases for ACL as most of the customers use the feature?
And also, how about testing breakout mode functionality on interface as well?

2) Would you please consider to test management functionality usig not only CLI but also OpenConfig
as some Japanese customers are interested in the feature?

[Essential Test Suite]
1) How about adding a test case for discard counters? In the production environment, it's useful for troubleshooting.

2) It would be better to verify whether the following commands works properly.
- sonic-clear counters (for clear counter operation)
- show techsupport (for troubleshooting operation)

3) In Layer3-functionality, do you plan to test IPv6 functionarity as well?
If not, would you please consider adding test cases for that?

4) It would be better to verify whether the session is successfully closed right after SSH disconnect from the client.
You can check it with the "show users" command.

5) The following commands are available in the newer version of SONiC image. So you should be able to test the commands.
- show processes cpu
- show processes memory
- show platform psustatus

[Scale Test Suite]
1) In TC_VLAN_SCALE, it would be better to verify whether the customer can also add member ports to a number of VLANs such as 1,024.

[Operation Test Suite]
1) In TC_Oper_03 to TC_Oper_11, the convergence time would be changed depending on the number of route entries.
How about doing these tests with differenct number of route entries such as 32K and 64K etries? It would be a good reference for the customers.

2) Could you please consider adding a performance testing as below? It would also be a good reference for the customers.
  - Start the traffic from IXIA 1 to IXIA 2 with wire rate and check if there is no loss in the traffic.
  - Send broadcast packets such as ARP request with high rate from IXIA 1 and check if it doesn't affect any operations on DUTs.
    The purpose of this test is to check if control packets (e.g, LACPDU) can be processed preferentially in SONiC even though a number of packets are trapped.
