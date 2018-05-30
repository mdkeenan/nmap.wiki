Port specific scan  
`sudo nmap 192.168.1.1 -p 23`

Port range specific scan  
`sudo nmap 192.168.1.1 -p 23-29`

Port scan multiple tcp/udp ports  
`sudo nmap 192.168.1.1 -p U:53,T:23-29,443`