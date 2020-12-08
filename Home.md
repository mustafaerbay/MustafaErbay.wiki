Welcome to the MustafaErbay wiki!

Docker container security

https://www.infoguard.ch/en/partners/twistlock-container-security



How to list all iptables rules on Linux
The procedure to list all rules on Linux is as follows:

Open the terminal app or login using ssh:
ssh user@server-name
To list all IPv4 rules :
sudo iptables -S
To list all IPv6 rules :
sudo ip6tables -S
To list all tables rules :
sudo iptables -L -v -n | more
To list all rules for INPUT tables :
sudo iptables -L INPUT -v -n
sudo iptables -S INPUT


https://www.cyberciti.biz/faq/how-to-list-all-iptables-rules-in-linux/