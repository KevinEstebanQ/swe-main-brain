[[DevSecOps]]

## Types of Nmap Scans with Examples

1. **TCP Connect Scan (Default Scan):**
    
    - Basic scan that opens a full TCP connection to each target port.
        
    - Example: nmap -sT target
        
2. **SYN Stealth Scan:**
    
    - Also known as a half-open scan, it sends SYN packets and analyzes responses.
        
    - Example: nmap -sS target
        
3. **UDP Scan:**
    
    - Sends UDP packets to target ports to identify open UDP services.
        
    - Example: nmap -sU target
        
4. **ACK Scan:**
    
    - Sends TCP ACK packets to determine firewall configurations.
        
    - Example: nmap -sA target
        
5. **Version Detection (-sV):**
    
    - Identifies service versions running on open ports.
        
    - Example: nmap -sV target
        
6. **OS Detection (-O):**
    
    - Attempts to identify the target's operating system.
        
    - Example: nmap -O target
        
7. **Script Scanning (-sC):**
    
    - Executes predefined scripts to gather additional information.
        
    - Example: nmap -sC target
        
8. **Ping Scans:**
    
    - Various ping techniques to check target's availability.
        
    - Example: nmap -PE target (ICMP Echo Request)
        
9. **Traceroute (–traceroute):**
    
    - Performs traceroute to determine the path packets take.
        
    - Example: nmap --traceroute target
        
10. **TCP Null Scan:**
    
    - Sends packets with no TCP flags set to observe responses.
        
    - Example: nmap -sN target
        
11. **TCP FIN Scan:**
    
    - Sends packets with FIN flag set to observe responses.
        
    - Example: nmap -sF target
        
12. **TCP Xmas Scan:**
    
    - Sends packets with various TCP flags set to observe responses.
        
    - Example: nmap -sX target

