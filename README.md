# Active-Reconnaissance-Practical-Notes-Commands
This repository contains my practical notes and hands-on learning from the Active Reconnaissance room on TryHackMe. It covers essential tools and techniques used to gather information about target systems in the initial phase of penetration testing.
🧠 What I Learned
Difference between Active vs Passive Reconnaissance
How data packets travel across networks
Identifying live hosts
Understanding network paths
Extracting service information using banner grabbing
🛠️ Tools & Commands
🔹 Ping (Check if host is alive)
ping 10.10.x.x

👉 Used to verify connectivity and detect live systems

🔹 Traceroute (Track packet path)
traceroute 10.10.x.x

👉 Shows how packets traverse through multiple routers

🔹 Telnet (Manual connection & banner grabbing)
telnet 10.10.x.x 80

Then:

GET / HTTP/1.1
Host: test

👉 Used to interact with web server manually and extract server info

🔹 Netcat (Banner grabbing)
nc 10.10.x.x 21

👉 Used to identify running services and versions (e.g., FTP server)

🔍 Key Concepts
Banner Grabbing → Extracting service information from open ports
Port 80 → HTTP (Web Server)
Port 21 → FTP
Connection Refused → Port is closed
Timeout / No Response → Possible firewall or filtering
⚡ Practical Insight

During this lab, I learned how attackers and security professionals gather information about a target system before attempting any exploitation. Even simple tools like ping and telnet can reveal critical details about a network.

🚀 Conclusion

Active reconnaissance is a crucial first step in penetration testing. Mastering these basic tools helps build a strong foundation in cybersecurity and prepares for advanced techniques like scanning and exploitation

#CyberSecurity #EthicalHacking #TryHackMe #Networking #PenetrationTesting
