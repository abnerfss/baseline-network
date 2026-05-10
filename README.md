# Baseline Traffic Signatures for Normal and Suspicious Network Traffic

This repository contains comprehensive baseline traffic signatures for identifying and analyzing normal and suspicious network traffic patterns.

## Overview

Network traffic signatures are essential patterns used to detect and classify network behavior. This project provides a curated collection of signatures that help distinguish between legitimate network communications and potentially malicious activities.

---

## Network Traffic Signatures

### Normal Traffic Signatures

Normal, legitimate network traffic typically exhibits the following characteristics:

- **FIN ACK** - Connection termination acknowledgement
- **PSH ACK** - Push data with acknowledgement
- **RST and RST ACK** - Connection reset operations

### Suspicious Traffic Signatures

#### Flag Combination Attacks

- **[SYN] and [FIN] bits set** - Invalid combination indicating suspicious activity
- **[SYN FIN PSH]** - Variant of illegal flag combination
- **[SYN FIN RST]** - Variant of illegal flag combination
- **[SYN FIN PSH RST]** - All variants of illegal [SYN FIN] combinations

#### Illegal Flags and Packets

- **[FIN] only** - A packet with only the FIN flag is illegal and can be used for network mapping and port scanning
- **NULL flags** - All six flags unset; these are illegal and indicative of suspicious activity
- **[SYN] with data** - A packet with only the [SYN] bit set at connection initiation should not contain additional data

#### Header Violations

- **Zero source or destination port** - Invalid port numbers indicating malformed packets
- **[ACK] flag without acknowledgement number** - If the [ACK] flag is set, the acknowledgement number must not be zero
- **Reserved bits set** - TCP reserves two bits for future use; if either or both are set, the packet is illegal

#### Address Anomalies

- **Broadcast destination** - Packets with broadcast addresses (ending with 0 or 255) as destination are illegal

---

## Usage

These signatures can be used to:

1. Configure network intrusion detection systems (IDS/IPS)
2. Develop firewall rules
3. Build network anomaly detection tools
4. Educate on network security best practices
5. Analyze and classify network traffic logs

---

## Contributing

Contributions are welcome! If you'd like to add more signatures or improve existing ones, please feel free to submit pull requests.

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Copyright © 2026 abnerfss**

---

## References

- TCP/IP Protocol Suite
- Network Traffic Analysis Best Practices
- NIST Cybersecurity Framework

---

## Support

For questions, issues, or suggestions, please open an issue in this repository.
