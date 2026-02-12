# IT Support System Check & Troubleshooting Report

**Student Name:** Innocentia Mbalenhle Jiwa  
**Course:** Technical Support Fundamentals  
**Date:** February 12, 2026

---

## 1. System Specifications
I used the `msinfo32` tool to verify the system hardware and OS environment. This ensures the machine is capable of running the required support tools.

* **OS Edition:** [e.g., Windows 11 Home]
* **Processor:** [e.g., AMD Ryzen 5 / Intel i7]
* **Total Physical Memory:** [e.g., 8.00 GB]

**[Screenshot 1: <img width="1485" height="755" alt="system png" src="https://github.com/user-attachments/assets/198277f7-8ccb-444f-86e6-e7b802208d3e" />
]**

---

## 2. Initial Network Status
Before troubleshooting, I verified the initial network state using the command line.
* **Command:** `ipconfig /all`
* **Goal:** To document the active MAC address and current IPv4 assignment.

**[Screenshot 2:<img width="1590" height="814" alt="network png" src="https://github.com/user-attachments/assets/2bebafc5-c0b4-4320-9c99-650106c3d84b" />
 ]**

---

## 3. Simulated Issue: Network Disconnection
I simulated a common "Limited or No Connectivity" ticket by dropping the current DHCP lease.
* **Step 1:** Executed `ipconfig /release` to disconnect from the local gateway.
* **Step 2:** Verified the failure by attempting to ping an external site.

**[Screenshot 3<img width="1595" height="810" alt="fail png" src="https://github.com/user-attachments/assets/00ad0036-265f-4a75-a1cf-db2baac6034c" />
:]**

---

## 4. Resolution and Verification
To resolve the issue and verify the fix, I performed the following technical steps:
1.  **Renew Lease:** Executed `ipconfig /renew` to request a new IP address.
2.  **DNS Verification:** Ran `nslookup google.com` to ensure the DNS server is resolving names correctly.
3.  **Final Ping:** Confirmed end-to-end connectivity with `ping 8.8.8.8`.

**[Screenshot 4:<img width="1583" height="811" alt="fix png" src="https://github.com/user-attachments/assets/2cd604a8-a212-460a-8133-e626be6d8bab" />
 ]**

---

## 5. Conclusion
The troubleshooting was successful. By releasing and renewing the IP configuration, the network adapter re-established a handshake with the DHCP server, restoring full internet access to the workstation.# IT-Support-SytemCheck
