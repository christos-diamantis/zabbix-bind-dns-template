# BIND DNS Monitoring Template for Zabbix

## Overview

BIND DNS monitoring template for Zabbix 7.0+

May work with Zabbix 6.4 as it uses dependent items logic, but hasn't been tested.

Monitors:
- DNS Query Types (A, AAAA, CNAME, MX, etc.)
- Query Success/Failure Rates
- TCP/UDP Distribution
- IPv4/IPv6 Request Distribution
- Authentication Answers
- Dropped Queries
- NXDOMAIN Responses

## Author

Christos Diamantis (christos-diamantis)

## Macros used

|Name|Description|Default|Type|
|----|-----------|-------|----|
|{$BIND_STAT_URL}|URL for BIND statistics endpoint|`http://127.0.0.1:8053/json`|Text macro|
|{$BIND_PORT}|Bind port|`53`|Text macro|

## Template links

There are no template links in this template.

## Discovery rules

There are no discovery rules.

## Items collected

|Name|Description|Type|Key and additional info|
|----|-----------|----|----|
|Get BIND stats|<p>Gets raw statistics from BIND JSON endpoint</p>|`HTTP agent`|bind.stats.get|
|Port 53 BIND |<p>Gets the remote status of port 53 on BIND</p>|`Zabbix agent`|net.tcp.service[tcp,{HOST.HOST},53]|
|Queries A|<p>Rate of A record queries</p>|`Dependent item`|bind.queries.a|
|Queries AAAA|<p>Rate of AAAA record queries</p>|`Dependent item`|bind.queries.aaaa|
|Queries ANY|<p>Rate of ANY queries</p>|`Dependent item`|bind.queries.ANY|
|Queries AuthAns|<p>Rate of queries authoritatively answered</p>|`Dependent item`|bind.queries.QryAuthAns|
|Queries AXFR|<p>Rate of AXFR queries</p>|`Dependent item`|bind.queries.axfr|
|Queries CDNSKEY|<p>Rate of CDNSKEY record queries</p>|`Dependent item`|bind.queries.cdnskey|
|Queries CNAME|<p>Rate of CNAME record queries</p>|`Dependent item`|bind.queries.cname|
|Queries DNSKEY|<p>Rate of DNSKEY record queries</p>|`Dependent item`|bind.queries.dnskey|
|Queries Dropped|<p>Rate of dropped queries</p>|`Dependent item`|bind.queries.QryDropped|
|Queries DS|<p>Rate of DS record queries</p>|`Dependent item`|bind.queries.ds|
|Queries Failure|<p>Rate of failed queries</p>|`Dependent item`|bind.queries.QryFailure|
|Queries HTTPS|<p>Rate of HTTPS queries</p>|`Dependent item`|bind.queries.https|
|Queries MX|<p>Rate of MX record queries</p>|`Dependent item`|bind.queries.mx|
|Queries NS|<p>Rate of NS record queries</p>|`Dependent item`|bind.queries.ns|
|Queries NXDOMAIN|<p>Rate of queries that returned NXDOMAIN</p>|`Dependent item`|bind.queries.QryNXDOMAIN|
|Queries Nxrrset|<p>Rate of queries that returned Nxrrset</p>|`Dependent item`|bind.queries.QryNxrrset|
|Queries Others|<p>Rate of other record queries</p>|`Dependent item`|bind.queries.others|
|Queries PTR|<p>Rate of PTR record queries</p>|`Dependent item`|bind.queries.ptr|
|Queries Requestv4|<p>Rate of IPv4 requests received</p>|`Dependent item`|bind.queries.Requestv4|
|Queries Requestv6|<p>Rate of IPv6 requests received</p>|`Dependent item`|bind.queries.Requestv6|
|Queries RRSIG|<p>Rate of RRSIG record queries</p>|`Dependent item`|bind.queries.rrsig|
|Queries SOA|<p>Rate of SOA record queries</p>|`Dependent item`|bind.queries.soa|
|Queries SPF|<p>Rate of SPF record queries</p>|`Dependent item`|bind.queries.spf|
|Queries SRV|<p>Rate of SRV record queries</p>|`Dependent item`|bind.queries.srv|
|Queries Success|<p>Rate of success queries</p>|`Dependent item`|bind.queries.QrySuccess|
|Queries TCP|<p>Rate of TCP queries</p>|`Dependent item`|bind.queries.QryTCP|
|Queries TLSA|<p>Rate of TLSA record queries</p>|`Dependent item`|bind.queries.tlsa|
|Queries TXT|<p>Rate of TXT record queries</p>|`Dependent item`|bind.queries.txt|
|Queries UDP|<p>Rate of UDP queries</p>|`Dependent item`|bind.queries.QryUDP|

## Triggers

|Name|Description|Expression|Priority|
|----|-----------|----------|--------|
|BIND port is down|<p>Bind port is not responding for 3 consecutive minutes</p>|<p>**Expression**: max(/ADAPTERA - BIND DNS by HTTP/net.tcp.service[tcp,{HOST.HOST},{$BIND_PORT}],3m)=0</p>|high|

## References

- [BIND Statistics Channel Documentation](https://bind9.readthedocs.io/en/latest/advanced.html#statistics-channel)
- [BIND JSON Stats Schema](https://ftp.isc.org/isc/bind9/cur/9.16/doc/arm/html/statistics.html)