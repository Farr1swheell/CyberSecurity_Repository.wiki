### Network Modeled in Packet Tracer:
<img width="1600" height="735" alt="image" src="https://github.com/user-attachments/assets/03e7b0ea-45be-475f-89b3-c6b157ba6134" />

### Configuring BGP

# TECH Journal — LAB 9-2: Configuring BGP

## Purpose

Extend the Foster 202 Company network using **BGP** between autonomous systems while retaining OSPF inside Foster. Provide external connectivity without adding static routes anywhere except the required default route on BTV-Router.

## Configuration Procedure

### 1. Configure External Interfaces

- Assign IP addresses and subnet masks to external router interfaces.
- Enable the interfaces using `no shutdown`.
- Configure serial clocking on the DCE end of the Pacific–Customer link.
- Verify directly connected neighbors using `ping`.

### 2. Start the BGP Process

On each router, start BGP using that router’s assigned autonomous system number:

```text
router bgp <AS-number>
```

| Router / Organization | AS Number |
|---|---:|
| Foster 202 Company — BTV-Router | 3033 |
| Vermont ISP | 1010 |
| Pacific ISP | 2054 |
| Partner Company | 34908 |
| Customer Company | 5132 |

### 3. Configure BGP Peers

Identify each directly connected BGP neighbor and its AS number:

```text
neighbor <peer-IP> remote-as <peer-AS>
```

For example, on BTV-Router:

```text
router bgp 3033
 neighbor 192.168.2.1 remote-as 1010
```

### 4. Advertise Networks

Advertise the networks assigned to each AS:

```text
network <network-address> mask <subnet-mask>
```

For example, on Vermont ISP:

```text
router bgp 1010
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252
```

### 5. Redistribute Foster’s OSPF Routes into BGP

On BTV-Router, redistribute OSPF process 1 into BGP so Foster’s internal routes can be advertised externally:

```text
router bgp 3033
 redistribute ospf 1
```

### 6. Configure and Advertise BTV’s Default Route

On BTV-Router, configure a default route toward Vermont ISP:

```text
ip route 0.0.0.0 0.0.0.0 192.168.2.1
```

Advertise the default route to Foster’s internal routers through OSPF:

```text
router ospf 1
 default-information originate
```

### 7. Verify Routing and Connectivity

Check BGP neighbors and routing tables:

```text
show ip bgp summary
show ip bgp
show ip route
```

From Customer PC, test connectivity to the Data-Center Station:

```text
ping 172.16.6.2
```

### 8. Save Configurations

On each configured routing device:

```text
copy running-config startup-config
```

Save the Packet Tracer project.

## How the Routing Works

OSPF supplies routes within Foster 202 Company. BGP exchanges routes between Foster, Vermont ISP, Pacific ISP, Partner Company, and Customer Company.

BTV-Router connects these routing environments:

- It advertises Foster’s OSPF routes into BGP using `redistribute ospf 1`.
- It uses a default route pointing to Vermont ISP at `192.168.2.1`.
- It advertises that default route into OSPF using `default-information originate`.

With this configuration, Foster’s internal routers can send external traffic toward BTV, while external routers can learn routes back to Foster’s internal networks.

The OSPF default route originates only when BTV has a default route available.
