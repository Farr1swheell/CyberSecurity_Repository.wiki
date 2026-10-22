## IP configuration

Assign the following addresses and masks to the appropriate router interfaces, and enable each interface.

| Network | Network address | Subnet mask | Gateway listed in lab | Gateway router |
| --- | --- | --- | --- | --- |
| Border–Data Center | 10.11.1.0 | 255.255.255.248 | 10.11.1.1 | Border |
| East–Data Center | 10.11.1.20 | 255.255.255.252 | 10.11.1.21 | East |
| Data Center–West | 10.11.1.32 | 255.255.255.252 | 10.11.1.33 | Data Center |
| East LAN | 10.11.20.0 | 255.255.255.0 | 10.11.20.1 | East |
| West LAN | 10.11.40.0 | 255.255.255.0 | 10.11.40.1 | West |

Interfaces facing each other on a router link belong to the same subnet but use different host addresses. For Border–Data Center, Border G0/0 uses `10.11.1.1` and Data Center G0/2 uses `10.11.1.2`, both with mask `255.255.255.248`.

### Router hostnames

Add your name to each router hostname.

<img width="365" height="33" alt="Screenshot 2026-10-22 105019" src="https://github.com/user-attachments/assets/834a7f92-f447-4467-a95b-659f1ed23b23" />

Assign IPs to the East and West PCs

### East-PC
<img width="348" height="107" alt="Screenshot 2026-10-22 104651" src="https://github.com/user-attachments/assets/21995daf-09ca-4d8a-99be-3a776dcee930" />

### West-PC
<img width="315" height="108" alt="Screenshot 2026-10-22 104747" src="https://github.com/user-attachments/assets/eee6f664-6701-4feb-b640-3899c581da61" />

## Configure OSPF

Create OSPF process 1 and select the local interfaces participating in area 0 using network statements for their directly connected networks. Border's network is `10.11.1.0/29`.

<img width="486" height="39" alt="Screenshot 2026-10-22 110021" src="https://github.com/user-attachments/assets/d6514b64-9544-44da-8046-01325159b4bc" />

Network statements use wildcard masks. Subtract each subnet-mask octet from 255: `255.255.255.248` becomes `0.0.0.7`.

## Test and verification

### East-PC → West-PC

The ping to `10.11.40.2` succeeds with four replies and 0% packet loss.

<img width="416" height="200" alt="Screenshot 2026-10-22 113043" src="https://github.com/user-attachments/assets/b9ace2f9-c6e9-49a9-9d59-2ed8b63c053d" />

### Data Center: show ip route
<img width="534" height="154" alt="Screenshot 2026-10-22 112459" src="https://github.com/user-attachments/assets/935cb136-a89c-4d8c-9ce3-34f622bfbb80" />

### East: show ip route
<img width="541" height="137" alt="Screenshot 2026-10-22 112515" src="https://github.com/user-attachments/assets/a59411c0-af65-46f2-b74c-b7497cc0473b" />

### West: show ip route
<img width="527" height="140" alt="Screenshot 2026-10-22 112533" src="https://github.com/user-attachments/assets/71b161f8-f9ee-422f-886a-9ab36ba07897" />

## Troubleshooting

### Destination unreachable during East-to-West ping

- Local gateway connectivity worked.
- Interface status and OSPF neighbors were checked on East, West, and Data Center.
- East's routing table was missing `10.11.40.0/24`; West had a route to East's LAN.

On West, include the West LAN in OSPF:

```text
configure terminal
router ospf 1
network 10.11.40.0 0.0.0.255 area 0
end
```

The final routing tables and successful ping above show the results after this correction.
