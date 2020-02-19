In this lab, we used the command "ipconfig /flushdns" to flush the dns resolver cache.

After pinging fake and real sites, we determined a few things.

There are unique authoritative name servers depending on what the suffix at the end of the url is. .gov is type SOA

DNS traffic uses specific ports, mainly port 53.

We also went over why DNS uses the UDP protocol: DNS uses UDP because it is faster and the small size of DNS requests often fit well within UDP segments


The url lookup also has an interesting looking reply code that it uses to determine what to do with the lookup.

Here are a few types of DNS Records:
a.	AAAA has a similar function to A, in which it maps hostnames to IPs, but it uses IPv6 rather than IPv4
b.	NS is what allows a DNS Zone to use specific Authoritative Name Servers
c.	LOC provides a specific physical location that is attached to a domain name
d.	RP denotes information about the specific person that holds responsibility over a certain domain. Ex: their email address
e.	APL is a list of address ranges 

