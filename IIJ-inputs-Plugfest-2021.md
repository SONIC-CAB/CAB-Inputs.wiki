Questions and comments on "Appendix-test-content.pdf"
================================================== =======

## Questions

Below are questions to "Appendix-test-content.pdf"

--Why is the Test Case ID so jumpy? (Partial excerpt? Only the cases remaining as a result of the examination are listed?)
    --At the beginning, "This document gives an overview of test cases that will be executed as part of the SONiC PlugFest." Is written, so is this a partial excerpt?

--Similarly, there are many test items that are listed on slide 6 of "Plugfest-KT-AN-generic_March10.pdf" but not here. Why?
    --Feature / Statistics, Operation / Latency, Operetion / Application and Flow views, WJH, etc. are missing.

--What HW and OS do you want to test?
    --Assuming the OS is the community version of SONiC, is the branch the latest in 202012 or master?

--TC_PLATFORM_001
    -Why is "show processes cpu" and "show processes memory" set to "not available"? 202012 branch outputs "top" equivalent

--TC_VLAN_SCALE is 1024 instead of 4096 because there is an upper limit constraint?

--TC_FDB_SCALE is limited to 32000 because there is an upper limit constraint?


## Comments

Better test / confirmation items to add to "Appendix-test-content.pdf"
No mention of items listed in "Plugfest-KT-AN-generic_March10.pdf" but not in "Appendix-test-content.pdf"

--TC_PLATFORM
    --Checking physical behavior such as FAN turning, LED lighting correctly (Link, Status etc)
        -"show platform" "show environment" etc works correctly = If you can control hw correctly, it may not be necessary
        --It will be a test closer to HW, but from the viewpoint of whether it can be controlled correctly, redundancy test of fan and power supply components is also done.
        --It may not be possible if it is a remote lab in the first place

--TC_PORT
    --"dropcounters" Must be able to get the drop count for each set REASON
        --https://github.com/Azure/SONiC/blob/master/doc/drop_counters/drop_counters_HLD.md
        --Since PORT_INGRESS_DROPS is assumed as COUNTER_TYPE, I commented on TC_PORT, but in the case of HW where only SWITCH_ (INGRESS | EGRESS) _DROPS can be used, in the appropriate frame
    --Dynamic port breakout works
        --https://github.com/Azure/SONiC/blob/master/doc/dynamic-port-breakout/sonic-dynamic-port-breakout-HLD.md
        --Assuming 100G to 25G x4
        --Dynamic (service restart unnecessary) breakout possible, link up
        --In the first place, the testability depends on the HW used.

--Category: Management
    --As a whole of this category such as NTP, Syslog and Ping
        --mgmtVrfEnabled: Works even if true (if the current condition is only the default VRF)
            --https://github.com/Azure/SONiC/blob/master/doc/mgmt/sonic_stretch_management_vrf_design.md
            -(If possible) Set restrictions so that ssh and SNMP are listened to only with mgmtVrf and not accepted by other VRFs, and it works as it is.
        -Works with IPv6 (if possible)

--TC_PING
    --IPv6 Linklocal addresses can also work with each other
    --Can work with VRF (not mgmt)

--TC_AAA
    --Not only TACACS but also RADIUS

--TC_TRACEROUTE
    --It works when the IP address of the interface is configured only with IPv6 linklocal in the BGP unnumbered environment.
        --Configure a BGP unnumbered environment with https://github.com/Azure/SONiC/blob/master/doc/mgmt/SONiC_Design_Doc_Unified_FRR_Mgmt_Interface.md

--TC_LACP
    -(Depending on the hash algorithm) 5 tuple Make sure you have a sufficient number of disjointed flows and that the links used are not extremely biased.
    -(If possible) The syslog is output when a member link is added or deleted due to a setting or failure like TC_LACP_003.

--TC_VLAN
    --If the range of IDs that can be used is decided, you can make it exactly as it is (2-4094 etc.)
        --If there is an upper limit, it does not have to be at the same time
    -(If possible) The entry of the MAC address table specified by per VLAN ID, per VLAN ID & interface, per VLAN ID & MAC address can be cleared.
    --Ability to learn the same MAC address with different VLAN IDs
    --The age out of MAC address works correctly according to the set value.

--TC_IP
    --It also works with IPv6
        --Since it is not specified as IPv4, it seems that it will be implemented.

--TC_BGP
    --Assuming https://github.com/Azure/SONiC/blob/master/doc/mgmt/SONiC_Design_Doc_Unified_FRR_Mgmt_Interface.md
    -"always_compare_med": "true" works as set
    -"load_balance_mp_relax": "true" works as set
    -"max_med_time" works according to the set value
    -"log_nbr_state_changes": "true" works as set
    -"ROUTE_REDISTRIBUTE" works as set
    -"ROUTE_MAP" works as set

--TC_ * _ SCALE
    -(Because the details of the confirmation method are not written, the indication around SCALE may have been taken into consideration.) Not only the stability / load when the resource is created, but also the load when creating / deleting a large number of resources. It is better to be able to confirm that there is no effect on irrelevant communication
        --However, if it is reflected in CONFIG_DB / runningconfig as a setting method, it is meaningful to see the effect at the time of setting, but if you write it in config_db.json and do it with "config reload -y", it will naturally have an effect, so it is meaningless.
    --Better if there is also a SCALE of VRF numbers
        --Is it more practical to run a BGP instance on each instance? Although it will be treated as TC_Mixed
    --It is better to have SCALE with the number of logical ports
        --"logical port number" is not a general term, but "number of VLANs passed by trunk VLAN port x number of interfaces"
            --If you pass 1000 VLANs through 30 interfaces, 30 x 1000 = 30000

--TC_VLAN_SCALE
    -It's better to be able to see if it's shared with other resources (the concern is that creating a VLAN doesn't consume the MAC address table)
        --Not required if you know that it is not in the specifications

--TC_FDB_SCALE
    --It is better if there are cases such as 1 VLAN x 32000 entry and 1000 VLAN x 32 entry even for the same 32000 entries.
    --It's better if you can try random MAC addresses or sequential MAC addresses and make sure that hash collisions don't occur.
    --It is necessary to confirm "I can learn completely, I can transfer all what I learned correctly, the load of the device at that time" and "It takes XX seconds to converge when switching, the load of the device at that time"
        --Is the latter only implemented by TC_Oper?

--TC_LACP_SCALE
    -I want you to confirm with "fast_rate: true"
        --If it is better to set it to false, it will be more stable with a lower load, so it is good to divide it into each case, but basically you should want to operate at fast, which switches quickly.

--TC_ROUTED_PORT, TC_SVI_SCALE
    --It is better to be able to check if it is shared with other resources (I am concerned that creating a Routed Port / SVI does not consume the VLAN ID internally).
        --Not required if you know that it is not in the specifications

--TC_BGP_SCALE
    -For routes, it is necessary to confirm "learning is complete, all learned things can be transferred correctly, the load of the device at that time" and "it takes XX seconds to converge when switching, the load of the device at that time".
        --Is the latter only implemented by TC_Oper?

--TC_Oper
    - BGP switching by GSHUT community