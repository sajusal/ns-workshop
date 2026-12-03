# SR OS Workshop

## Topology

![image](day3-topo.png)

## MD-CLI Command Reference

Below is a reference table with some commonly used commands for CLI navigation.

| Action | Command |
| --- | --- |
| Enter candidate mode | `configure private` |
| Commit configuration changes | `commit` |
| Delete configuration elements | `delete {command path}` |
| Discard configuration changes | `discard` |
| Compare candidate to running | `compare /` |
| View configuration in current context | `info` |
| View configuration in flat format | `info full-context` |
| View full configuration of router | `admin show config` |
| Search for keyword in output | `<command> \| match {keyword}` |
| Find a command | `tree flat detail \| match <keyword>` |
| Exit candidate mode | `exit` |
| Exit from router | `logout` |

<details>
<summary>Day 2 section - Ports, ISIS, BGP, SR-MPLS </summary>

## Configure Ports

```bash
/configure port 1/1/c1 admin-state enable connector breakout c1-100g
/configure port 1/1/c1/1 admin-state enable
```

Compare and commit

## Configure Interface

Replace X in IP address with your router number

```bash
/configure router "Base" interface "to-core" port 1/1/c1/1
/configure router "Base" interface "to-core" ipv4 primary address 192.168.X.0 prefix-length 31
```

Compare and commit

## Configure System Loopback

Replace IP with the correct System loopback IP of your router based on the topology.

```bash
/configure router interface "system" ipv4 primary address X.X.X.X prefix-length 32
```

Compare and commit

### Verify Port and Interface status

```bash
show port
```

```bash
show router interface
```

Ping the core interface IP

Replace X in IP address with your router number

```bash
ping 192.168.X.1
```

## Configure BFD

```bash
/configure router interface "to-core" ipv4 bfd admin-state enable
```

## Configure ISIS

```bash
/configure router isis admin-state enable area-address 49.0000
/configure router "Base" isis 0 interface "system" passive true
/configure router "Base" isis 0 interface "system" interface-type point-to-point
/configure router "Base" isis 0 interface "to-core" interface-type point-to-point
```

Compare and commit

### Verify ISIS status

```bash
show router isis adjacency
```

```bash
show router isis database
```

## Enable BFD for ISIS

```bash
/configure router isis interface "to-core" bfd-liveness ipv4
```

### Verify BFD status

```bash
show router bfd session
```

## Configure SR-MPLS

Replace X in SID index with your router number

```bash
/configure router "Base" mpls-labels sr-labels start 21000
/configure router "Base" mpls-labels sr-labels end 22000
/configure router "Base" isis 0 advertise-router-capability as
/configure router "Base" isis 0 traffic-engineering true
/configure router "Base" isis 0 segment-routing admin-state enable
/configure router "Base" isis 0 segment-routing prefix-sid-range global
/configure router "Base" isis 0 interface "system" ipv4-node-sid index X
```

Compare and commit

### Verify SR-MPLS

```bash
show router tunnel-table
```

```bash
tools dump router segment-routing tunnel
```

## Configure BGP

```bash
/configure router "Base" autonomous-system 64500
/configure router "Base" bgp group "edge" type internal
/configure router "Base" bgp group "edge" peer-as 64500
/configure router "Base" bgp neighbor "100.100.100.100" group "edge"
```

Compare and commit

### Verify BGP status

```bash
show router bgp summary
```

```bash
show router bgp neighbor "100.100.100.100" advertised-routes ipv4
```

```bash
show router route-table
```

## Configure BGP Policies

Create a loopback and advertise it in BGP.

Replace X in loopback IP with your router number.

```bash
/configure router "Base" interface "my-loopback" ipv4 primary address 22.X.22.X prefix-length 32
/configure router "Base" interface "my-loopback" loopback

/configure policy-options community "COM-TR" member "65535:100"
/configure policy-options prefix-list "loopbacks" prefix 22.X.22.X/32 type exact

/configure policy-options policy-statement "policy-tr" entry-type named
/configure policy-options policy-statement "policy-tr" insert named-entry "CUST A" beginning
/configure policy-options policy-statement "policy-tr" named-entry "CUST A" from prefix-list ["loopbacks"]
/configure policy-options policy-statement "policy-tr" named-entry "CUST A" from protocol name [direct]
/configure policy-options policy-statement "policy-tr" named-entry "CUST A" action action-type accept
/configure policy-options policy-statement "policy-tr" named-entry "CUST A" action community add ["COM-TR"]

/configure router "Base" bgp neighbor "100.100.100.100" export policy ["policy-tr"]
```

### Verify BGP Policy

The policy is applied to export the loopback IP to the Core device.

Check the list of advertised routes to the Core neighbor.

```bash
show router bgp neighbor "100.100.100.100" advertised-routes
```

Check the RIB-OUT to see the detailed of the advertised route and make sure the community value is added.

Replace X in the IP with your router number.

```bash
show router bgp routes 22.X.22.X ipv4 hunt
```

## Enable NETCONF

Enable NETCONF listen mode. Default port is 830.

Enable config auto save when commit is done via NETCONF

```bash
/configure system management-interface netconf auto-config-save true
/configure system management-interface netconf listen admin-state enable
/configure system management-interface netconf listen port 830
```

Enable NETCONF RPCs under user profile:

Example is for `administrative` profile which is default.

```bash
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization action true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization cancel-commit true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization close-session true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization commit true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization copy-config true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization create-subscription true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization delete-config true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization discard-changes true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization edit-config true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization get true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization get-config true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization get-data true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization get-schema true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization kill-session true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization lock true
/configure system security aaa local-profiles profile "administrative" netconf base-op-authorization validate true
```

Assign profile to user and enable NETCONF access for user.

Example is for `admin` user.

```bash
/configure system security user-params local-user user "admin" access netconf true
/configure system security user-params local-user user "admin" console member ["administrative"]
```

Compare and commit

### Connecting to SR OS using NETCONF

From the VM, run:

```xml
ssh -p 830 admin@<router-name> -s netconf
```

Upon receiving this request, SR OS will respond with list of capabilities in a Hello RPC.

Before sending further RPCs, the user should respond back with a Hello.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<hello xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
<capabilities>
<capability>urn:ietf:params:netconf:base:1.0</capability>
</capabilities>
</hello>
]]>]]>
```

### Verify current running version

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rpc message-id="101" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <get>
    <filter type="subtree">
      <state xmlns="urn:nokia.com:sros:ns:yang:sr:state">
        <system>
          <version>
            <version-string/>
          </version>
        </system>
      </state>
    </filter>
  </get>
</rpc>
]]>]]>
```

### Verify BGP config using GET:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rpc message-id="101" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
<get-config>
  <source>
    <candidate/>
  </source>
  <filter>
    <configure xmlns="urn:nokia.com:sros:ns:yang:sr:conf">
      <router>
        <bgp/>
      </router>
    </configure>
  </filter>
</get-config>
</rpc>
]]>]]>
```

### Add a new BGP neighbor

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rpc message-id="0" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" xmlns:yang="urn:ietf:params:xml:ns:yang:1">
    <edit-config>
        <target><candidate/></target>
        <config>
            <configure xmlns="urn:nokia.com:sros:ns:yang:sr:conf" xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0" xmlns:nokia-attr="urn:nokia.com:sros:ns:yang:sr:attributes">
                <router>
                    <router-name>Base</router-name>
                    <bgp>
                        <neighbor>
                            <ip-address>55.55.55.55</ip-address>
                            <group>edge</group>
                        </neighbor>
                    </bgp>
                </router>
            </configure>
        </config>
    </edit-config>
</rpc>
]]>]]>
```

### Commit via NETCONF

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rpc message-id="101" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <commit> 
  </commit>
</rpc>
]]>]]>
```

Run the previous GET config RPC to verify if the BGP neighbor has been created.

### Disconnect NETCONF session

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rpc message-id="101" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <close-session/>
</rpc>
]]>]]>
```

## Enable gNMI

```bash
/configure system grpc admin-state enable
/configure system grpc allow-unsecure-connection
/configure system grpc gnmi admin-state enable
/configure system grpc gnmi auto-config-save true
/configure system security user-params local-user user "admin" access grpc true
/configure system security aaa local-profiles profile "administrative" grpc rpc-authorization gnmi-capabilities permit
/configure system security aaa local-profiles profile "administrative" grpc rpc-authorization gnmi-get permit
/configure system security aaa local-profiles profile "administrative" grpc rpc-authorization gnmi-set permit
/configure system security aaa local-profiles profile "administrative" grpc rpc-authorization gnmi-subscribe permit
```

Compare and commit (config is already pushed by Containerlab by default)

### Connecting to SR OS using gNMI

Install `gnmic` if not installed

```bash
bash -c "$(curl -sL https://get-gnmic.openconfig.net)"
```

Check gNMI capabilities

Replace password with the correct value

```bash
gnmic -a r1 -u admin -p <password> --insecure cap
```

Check gNMI GET

```bash
gnmic -a r1 -u admin -p <password> --insecure get --path /configure/port[port-id=1/1/c1/1]
```

Check gNMI SET

```bash
gnmic -a r1 -u admin -p <password> --insecure set --update-path /configure/port[port-id=1/1/c1/1]/description --update-value "SROS workshop gNMI test"
```

Run the previous GET request to verify if the description is set.

Check gNMI GET for STATE datastore

```bash
gnmic -a r1 -u admin -p <password> --insecure get --path /state/port[port-id=1/1/c1/1]/statistics
```

Check gNMI Subscribe

```bash
gnmic -a r1 -u admin -p <password> --insecure sub --stream-mode sample --sample-interval 10s --path /state/port[port-id=1/1/c1/1]/statistics/in-octets
```

Check gNMI Subscribe ON-CHANGE

```bash
gnmic -a r1 -u admin -p <password> --insecure sub --stream-mode on-change --path /state/router[router-name=Base]/bgp/neighbor[ip-address=100.100.100.100]/statistics/session-state
```

This request is monitoring the BGP neighbor state. Login to the router and shutdown the BGP neighbor

```bash
/configure router bgp neighbor "100.100.100.100" admin-state disable
```

Commit

Verify gNMI messages.

Enable the neighbor and verify the gNMI messages.


```bash
/configure router bgp neighbor "100.100.100.100" admin-state enable
```

Commit

</details>

## Pre-Checks

Before starting to configure services, check the following.

Verify ISIS adjacency is UP:

```bash
show router isis adjacency
```

Verify BGP session is UP for EVPN and VPN-IPv4 SAFI

```bash
show router bgp summary
```

Verify SR-ISIS tunnels are UP

```bash
show router tunnel-table
```

## Configuring VPLS

### Configure client facing port

```bash
/configure port 1/1/c6 admin-state enable
/configure port 1/1/c6 connector breakout c1-100g
/configure port 1/1/c6/1 admin-state enable
/configure port 1/1/c6/1 ethernet mode access
/configure port 1/1/c6/1 ethernet encap-type dot1q
```

Compare and commit

Check port status:

```bash
show port
```

### Configure SDP

Replace X in SDP ID with your Router number

```bash
/configure router "Base" ldp admin-state enable
/configure router "Base" ldp interface-parameters interface "to-pe" ipv4 admin-state enable
/configure service sdp X admin-state enable delivery-type mpls sr-isis true far-end ip-address 100.100.100.100
```

Compare and commit

Check SDP status:

```bash
show service sdp
```

### Configure VPLS

Replace X in the config with your Router number

```bash
/configure service vpls "ns-vpls-1" admin-state enable
/configure service vpls "ns-vpls-1" service-id 10X
/configure service vpls "ns-vpls-1" customer "1"
/configure service vpls "ns-vpls-1" spoke-sdp X:10X
/configure service vpls "ns-vpls-1" sap 1/1/c6/1:10
```

Compare and commit

Check VPLS status:

```bash
show service id 10X base
```

### Ping between clients

Login to the A side client using:

ssh root@clientname
Password is `password`

Ping remote side

```bash
ping -c 3 172.10.X.20
```

Verify the MAC table for the VPLS:

```bash
show service id 10X fdb detail
```

## Configuring EVPN-VPLS

Verify BGP is advertising EVPN SAFI

```bash
show router bgp summary
```

### Configure EVPN-VPLS

Replace X in the config with your Router number

```bash
/configure service vpls "ns-evpn-vpls-1" admin-state enable
/configure service vpls "ns-evpn-vpls-1" service-id 11X
/configure service vpls "ns-evpn-vpls-1" customer "1"
/configure service vpls "ns-evpn-vpls-1" bgp 1 route-distinguisher "64500:11X"
/configure service vpls "ns-evpn-vpls-1" bgp 1 route-target export "target:64500:11X"
/configure service vpls "ns-evpn-vpls-1" bgp 1 route-target import "target:64500:11X"
/configure service vpls "ns-evpn-vpls-1" bgp-evpn evi 11X
/configure service vpls "ns-evpn-vpls-1" bgp-evpn mpls 1 admin-state enable
/configure service vpls "ns-evpn-vpls-1" bgp-evpn mpls 1 auto-bind-tunnel resolution filter
/configure service vpls "ns-evpn-vpls-1" bgp-evpn mpls 1 auto-bind-tunnel resolution-filter sr-isis true
/configure service vpls "ns-evpn-vpls-1" sap 1/1/c6/1:20 { }
```

Compare and commit

Verify EVPN-VPLS status

```bash
show service id 11X base
```

Check EVPN Type 3 route

```base
show router bgp routes evpn incl-mcast
```

### Ping between clients

Login to the A side client using:

ssh root@clientname
Password is `password`

Ping remote side

```bash
ping -c 3 172.20.X.20
```

Verify EVPN Type 2 route on your router:

```bash
show router bgp routes evpn mac
```

## Configuring IP-VPN

Verify BGP is advertising VPN-IPv4 SAFI

```bash
show router bgp summary
```

### Configure IP-VPN

Replace X in the config with your Router number

```bash
/configure service vprn "ns-vprn-1" admin-state enable
/configure service vprn "ns-vprn-1" service-id 12X
/configure service vprn "ns-vprn-1" customer "1"
/configure service vprn "ns-vprn-1" autonomous-system 645X
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls admin-state enable
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls route-distinguisher "X.X.X.X:645X"
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls vrf-target import-community "target:645X:12X"
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls vrf-target export-community "target:645X:12X"
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls auto-bind-tunnel resolution filter
/configure service vprn "ns-vprn-1" bgp-ipvpn mpls auto-bind-tunnel resolution-filter sr-isis true
/configure service vprn "ns-vprn-1" interface "to-ca" ipv4 primary address 172.30.X.1
/configure service vprn "ns-vprn-1" interface "to-ca" ipv4 primary prefix-length 24
/configure service vprn "ns-vprn-1" interface "to-ca" { sap 1/1/c6/1:30 }
```

Compare and commit

Verify IP-VPN service status

```bash
show service id 12X base
```

Check VPN-IPv4 routes

```bash
show router bgp routes vpn-ipv4
```

### Ping between clients

Login to the A side client using:

ssh root@clientname
Password is `password`

Ping remote side

```bash
ping -c 3 172.31.X.10
```

## General Service show commands

To view list of all services:

```
show service service-using
```

To view list of all SAPs:

```
show service sap-using
```

To view list of SDPs and their status;

```
show service sdp
```

To view list of SDPs binded to a service:

```
show service sdp-using
```

To view status of a service:

```
show service id "ns-vpls-1" base
```

To view details of a service:

```
show service id "ns-vpls-1" all | no-more
```

To view service SAP stats:

```
show service id "ns-vpls-1" sap "1/1/c6/1:10" stats
```

## ACL

### Control plane protection

Login to the `PE` router and SSH to your router using the interface IP.

Replace X with your Router number

```bash
ssh 192.168.X.0
```

SSH will be successful.

Now login to your router and create the below CPM filter policy to block SSH coming from interface IP.

```bash
/configure filter match-list ip-prefix-list "Interface-IP" prefix 192.168.0.0/16
/configure system security cpm-filter default-action accept
/configure system security cpm-filter ip-filter admin-state enable
/configure system security cpm-filter ip-filter entry 10 match protocol tcp
/configure system security cpm-filter ip-filter entry 10 match dst-ip ip-prefix-list ["Interface-IP"]
/configure system security cpm-filter ip-filter entry 10 match dst-port eq 22
/configure system security cpm-filter ip-filter entry 10 action drop
```

Compare and commit

Now from the `PE` router try to SSH again to your router using the Interface IP. SSH should be blocked now.

Replace X with your Router number

```bash
ssh 192.168.1.0
```

Verify the filter stats and check if Dropped pkts counter incremented

```bash
show system security cpm-filter ip-filter entry 10
```

### Data plane protection

Configure IP filter

```bash
/configure { filter match-list ip-prefix-list "Cust-IP" prefix 172.31.0.0/16 }
/configure filter ip-filter "Cust-ACL-ingress" filter-id 55
/configure filter ip-filter "Cust-ACL-ingress" entry 10 match protocol icmp
/configure filter ip-filter "Cust-ACL-ingress" entry 10 match dst-ip ip-prefix-list ["Cust-IP"]
/configure filter ip-filter "Cust-ACL-ingress" entry 10 action accept
```

Apply the IP filter to the IP-VPN ingress interface

```bash
/configure service vprn "ns-vprn-1" interface "to-ca" sap 1/1/c6/1:30 ingress filter ip "Cust-ACL-ingress"
```

Compare and commit

Login to the A side client using:

ssh root@clientname
Password is `password`

Ping remote side

```bash
ping 172.31.X.10
```
Keep the ping running and check the IP filter stats.

```bash
show filter ip "Cust-ACL-ingress" entry 10 | match Matches
```

Change the filter action to drop

```bash
/configure filter ip-filter "Cust-ACL-ingress" entry 10 action drop
```

Compare and commit

The ping should stop working now.

Change the policy to accept before proceeding to next section.

```bash
/configure filter ip-filter "Cust-ACL-ingress" entry 10 action accept
```

Compare and commit

## QoS

### QoS - Classification

At Service Ingress, Classification is configured in a `sap-ingress` policy.

```
/configure qos sap-ingress "CE-ingress-QoS" policy-id 11
/configure qos sap-ingress "CE-ingress-QoS" dscp cs1 fc "af"
```

The `sap-ingress` policy is applied to the service SAP.

```
/configure service vprn "ns-vprn-1" interface "to-ca" sap 1/1/c6/1:30 ingress qos sap-ingress policy-name "CE-ingress-QoS"
```

Compare and commit

### QoS - Queuing

At Service Ingress, Queuing is configured in a `sap-ingress` policy.

```bash
/configure qos sap-ingress "CE-ingress-QoS" queue 2 rate pir 100
/configure qos sap-ingress "CE-ingress-QoS" queue 2 rate cir 100
/configure qos sap-ingress "CE-ingress-QoS" fc "af" queue 2
/configure qos sap-ingress "CE-ingress-QoS" fc "af" profile in
```

At Service Egress, Queuing is configured in a `sap-egress` policy.

```bash
/configure qos sap-egress "CE-egress-QoS" policy-id 12
/configure qos sap-egress "CE-egress-QoS" queue 3 rate pir 100
/configure qos sap-egress "CE-egress-QoS" queue 3 rate cir 100
/configure qos sap-egress "CE-egress-QoS" fc be queue 3
```

Both `sap-ingress` and `sap-egress` policies are applied under the service SAP.

```
/configure service vprn "ns-vprn-1" interface "to-ca" sap 1/1/c6/1:30 ingress qos sap-ingress policy-name "CE-ingress-QoS"
/configure service vprn "ns-vprn-1" interface "to-ca" sap 1/1/c6/1:30 egress qos sap-egress policy-name "CE-egress-QoS"
```

Compare and commit

Check if classification is working using a ping test from the client.

Login to the A side client using:

ssh root@clientname
Password is `password`

Ping remote side. Replace X with your Router number.

```bash
ping 172.31.X.10
```
Keep the ping running and check the service SAP stats.

```bash
show service id "ns-vprn-1" sap "1/1/c6/1:30" stats
```

The counters for `Ingress Queue 1` should be incrementing as DSCP value is `CS0`.

Stop the ping and clear the counters.

```bash
clear service statistics sap "1/1/c6/1:30" all
```

Now, let's do a ping with DSCP value of `CS1` to match our ingress classification policy.

Replace X with your Router number.

```bash
ping -Q 34 172.31.X.10
```

Keep the ping running and check the service SAP stats.

```bash
show service id "ns-vprn-1" sap "1/1/c6/1:30" stats
```

Now the counters for Ingress Queue 2 should be incrementing as DSCP `CS1` is mapped to Queue 2.


### QoS - Scheduling

The example shows a simple port-based scheduler that can be applied to schedule traffic out of a network facing port. SR OS also supports Hierarchical schedulers and Slope policies.

Similar policies can also be applied under a `sap-egress` policy to schedule multiple traffic types at Service egress.

```bash
/configure qos port-scheduler-policy "simple-scheduler" max-rate 100000000
/configure qos port-scheduler-policy "simple-scheduler" level 1 rate pir 90
/configure qos port-scheduler-policy "simple-scheduler" level 1 rate cir 10
/configure qos port-scheduler-policy "simple-scheduler" level 6 rate pir max
/configure qos port-scheduler-policy "simple-scheduler" level 6 rate cir max
/configure qos port-scheduler-policy "simple-scheduler" level 7 rate pir max
/configure qos port-scheduler-policy "simple-scheduler" level 7 rate cir max
/configure qos port-scheduler-policy "simple-scheduler" level 8 rate pir max
/configure qos port-scheduler-policy "simple-scheduler" level 8 rate cir max
```

The port based scheduler policy is applied to the physical port.

```
/configure port 1/1/c6/1 ethernet egress port-scheduler-policy policy-name "simple-scheduler"
```

Compare and commit

### Qos - Remarking

At Service Egress, remarking is configured in the `sap-egress` policy.

```bash
/configure qos sap-egress "CE-egress-QoS" fc be dscp in-profile cs4
/configure qos sap-egress "CE-egress-QoS" fc be dscp out-profile cs4
/configure qos sap-egress "CE-egress-QoS" fc af dscp in-profile cs4
/configure qos sap-egress "CE-egress-QoS" fc af dscp out-profile cs4
```

The `sap-egress` policy is applied under the service SAP context.

```bash
/configure service vprn "ns-vprn-1" interface "to-ca" sap 1/1/c6/1:30 egress qos sap-egress policy-name "CE-egress-QoS"
```

Compare and commit

The ICMP ping responses coming in on the A side client should now have DSCP value of `CS4`.
