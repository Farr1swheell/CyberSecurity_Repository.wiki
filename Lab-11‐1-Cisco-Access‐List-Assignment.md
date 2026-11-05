# Tech Journal: Lab 11-1 — Cisco Access Lists

## Commands to Configure Standard and Extended ACLs

### Standard ACL — R3

I configured the standard ACL `STND-1` to block traffic from `192.168.11.0/24` while permitting all other traffic. I applied it inbound on R3’s `Serial0/0/0` interface.

```text
enable
configure terminal
ip access-list standard STND-1
 deny 192.168.11.0 0.0.0.255
 permit any
exit
interface serial0/0/0
 ip access-group STND-1 in
end
```

To test the ACL, I pinged PC5 from PC3. The documented result was `Destination host unreachable`, indicating that the traffic was blocked.

### Extended ACL — R2

I configured the extended ACL `EXTND-1` to prevent `192.168.10.0/24` from reaching the simulated Internet address, `200.200.200.1`. All other IP traffic was permitted. I applied the ACL outbound on R2’s `Serial0/0/0` interface.

```text
enable
configure terminal
ip access-list extended EXTND-1
 deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
 permit ip any any
exit
interface serial0/0/0
 ip access-group EXTND-1 out
end
```

The documented test from PC1 or PC2 to `200.200.200.1` failed with `Destination host unreachable`, as expected.

### Extended ACL — R1 Web and Mail Access

I created the `WebMail` extended ACL to permit SMTP traffic on TCP port 25 to the mail server and HTTP traffic on TCP port 80 to the web server. The final entry denied all other IP traffic.

```text
enable
configure terminal
ip access-list extended WebMail
 permit tcp any host 192.168.20.200 eq 25
 permit tcp any host 192.168.20.201 eq 80
 deny ip any any
end
```

The documented service tests were:

| Service | Test | Result |
| --- | --- | --- |
| Mail | `telnet 192.168.20.200 25` | Connection opened |
| Web | Navigate to `http://192.168.20.201` | Web page loaded |

### Verification

1. Compared the written instructions with the configuration examples and assessment screenshot to identify the intended router, ACL type, and traffic direction.
2. Checked the configured ACLs on each router:

   ```text
   show ip access-lists
   ```

3. Reviewed the recorded match counters:
   - R2’s deny entry showed 8 matches.
   - R3’s deny entry showed 4 matches.
   - These counters supported that the test traffic reached the blocking rules.

4. Compared connectivity results against the expected behavior:
   - Restricted network traffic was blocked.
   - Connections to the permitted mail and web services succeeded.
