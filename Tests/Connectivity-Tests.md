# Connectivity Tests

The following tests were performed to check network connectivity between HQ and Rabat.

## 1. WAN Connectivity

**Source:** R-HQ

**Command:**
```bash
ping 10.0.0.2
```

**Result:** Successful

- Packets sent: 5
- Packets received: 5
- Success rate: 100%

## 2. Inter-Site Connectivity

The following ping tests were successful:

| Source | Destination | Result |
|---|---|---|
| PC1-HQ | PC1-RABAT | Successful |
| PC1-HQ | PC2-RABAT | Successful |
| PC1-RABAT | PC1-HQ | Successful |
| PC1-RABAT | Server-HQ | Successful |

## 3. Traceroute Test

**Source:** PC1-HQ

**Destination:** PC1-RABAT

**Command:**
```bash
tracert 192.168.20.2
```

**Result:** Successful

The traffic reached the destination in 3 hops.

| Hop | IP Address | Description |
|---:|---|---|
| 1 | 192.168.10.1 | HQ Default Gateway |
| 2 | 10.0.0.2 | Rabat WAN Interface |
| 3 | 192.168.20.2 | Destination PC |

## 4. Conclusion

All tested connections were successful.

Communication between the two sites was verified using ping and tracert.
