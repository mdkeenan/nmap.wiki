**Port specific scan**  
`sudo nmap scanme.nmap.org -p 23`

**Port range specific scan**  
`sudo nmap scanme.nmap.org -p 23-29`

**Port scan multiple tcp/udp ports**  
`sudo nmap scanme.nmap.org -p U:53,T:23-29,443`

**Port scan with reason**  
`sudo nmap scanme.nmap.org --reason`  


