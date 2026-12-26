# firewall_rule_firewalld

Implementation bridge to firewalld rich rules. Use
[firewall_rule](firewall_rule.md) with a firewalld parent.

Firewalld rich rules apply to a zone. An interface such as `lo` cannot
restrict an individual rich rule. A zone may contain several interfaces
or sources, so check its scope before migrating an interface match.

The generic firewall accepts `log_level :low` for compatibility. It
controls UFW logging. On firewalld, configure logging per rich rule.
Structured rich rules accept priorities from -32768 through 32767 and
require consistent IP families across addresses and the explicit family.
A raw rich rule takes precedence over structured rendering options.

Use `service 'ssh'` on a generic firewalld rule to match a named service.
