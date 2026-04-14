[[DevSecOps]]

1. Hacker tries an unsuccessful attempt to enter a private network via a firewall
2. Hacker finds vulnerable server that can be attacked via SSRF attack
	1. SSRF abuse the trust relationship between internal systems
3. Hacker can now scan outside and inside ports and get to remote code execution


## TYPES OF FORGERIES
#Blind
1.  most basic, URL is sent and no data is returned
#SemiBlind
2. URL return data has some potentially useful information for hacker to use in his future probing
#NonBlind
3. Data from any URI (Uniform Resource Identifier) is returned

## methods of prevention
Sanitize and validate input data
disallow http redirects
create whitelists