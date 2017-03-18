# cat /etc/config/network
```bash
config interface 'loopback'
	option ifname 'lo'
	option proto 'static'
	option ipaddr '127.0.0.1'
	option netmask '255.0.0.0'

config globals 'globals'
	option ula_prefix 'fd82:986c:b98f::/48'

config interface 'lan'
	option type 'bridge'
	option ifname 'eth0.1'
	option proto 'static'
	option netmask '255.255.255.0'
	option ip6assign '60'
	option ipaddr '192.168.1.14'
	option gateway '192.168.1.1'
	option dns '192.168.1.1'

config device 'lan_dev'
	option name 'eth0.1'
	option macaddr '20:0a:8e:db:7a:ac'

config switch
	option name 'switch0'
	option reset '1'
	option enable_vlan '1'

config switch_vlan
	option device 'switch0'
	option vlan '1'
	option ports '4 6t'

config switch_port
	option device 'switch0'
	option port '4'
	option pvid '1'

config switch_port
	option device 'switch0'
	option port '6'
	option pvid '1'

config interface 'service'
	option proto 'static'
	option ipaddr '192.168.169.1'
	option netmask '255.255.255.0'
	option gateway '192.168.169.1'
	option dns '192.168.169.1'

config route
	option interface 'lan'
	option target '0.0.0.0'
	option netmask '0.0.0.0'
	option gateway '192.168.1.1'

config route
	option interface 'service'
	option target '0.0.0.0'
	option netmask '0.0.0.0'
	option gateway '192.168.1.1'
```
# cat /etc/config/wireless
```bash
config wifi-device 'radio0'
	option type 'mac80211'
	option hwmode '11g'
	option path 'platform/10180000.wmac'
	option country '00'
	option channel '1'
	option htmode 'HT40'
	option txpower '17'
	option distance '30'

config wifi-iface 'default_radio0'
	option device 'radio0'
	option mode 'ap'
	option encryption 'none'
	option hidden '1'
	option ssid 'service'
	option network 'service'
	option ifname 'service'

config wifi-iface
	option ssid 'casa'
	option device 'radio0'
	option mode 'sta'
	option bssid '90:F6:52:57:57:F0'
	option key 'wifipassword'
	option wds '1'
	option network 'lan'
	option ifname 'casa'
	option encryption 'psk-mixed+tkip+ccmp'
	option disabled '1'

config wifi-iface
	option device 'radio0'
	option mode 'ap'
	option ssid 'casa'
	option network 'lan'
	option hidden '1'
	option encryption 'psk-mixed+tkip+ccmp'
	option key 'wifipassword'
	option disabled '1'
```

# cat /etc/config/firewall
```bash
config defaults
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'REJECT'

config zone
	option name 'lan'
	option input 'ACCEPT'
	option output 'ACCEPT'
	option forward 'ACCEPT'
	option network 'lan'
	option masq '1'
	option mtu_fix '1'

config zone
	option output 'ACCEPT'
	option name 'service'
	option network 'service'
	option input 'ACCEPT'
	option forward 'ACCEPT'

config rule
	option name 'Allow-DHCP-Renew'
	option proto 'udp'
	option dest_port '67-68'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-Ping'
	option proto 'icmp'
	option icmp_type 'echo-request'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-IGMP'
	option proto 'igmp'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-DHCPv6'
	option proto 'udp'
	option src_ip 'fc00::/6'
	option dest_ip 'fc00::/6'
	option dest_port '546'
	option family 'ipv6'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-MLD'
	option proto 'icmp'
	option src_ip 'fe80::/10'
	list icmp_type '130/0'
	list icmp_type '131/0'
	list icmp_type '132/0'
	list icmp_type '143/0'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-ICMPv6-Input'
	option proto 'icmp'
	list icmp_type 'echo-request'
	list icmp_type 'echo-reply'
	list icmp_type 'destination-unreachable'
	list icmp_type 'packet-too-big'
	list icmp_type 'time-exceeded'
	list icmp_type 'bad-header'
	list icmp_type 'unknown-header-type'
	list icmp_type 'router-solicitation'
	list icmp_type 'neighbour-solicitation'
	list icmp_type 'router-advertisement'
	list icmp_type 'neighbour-advertisement'
	option limit '1000/sec'
	option target 'ACCEPT'
	option src 'service'

config rule
	option name 'Allow-ICMPv6-Forward'
	option dest '*'
	option proto 'icmp'
	list icmp_type 'echo-request'
	list icmp_type 'echo-reply'
	list icmp_type 'destination-unreachable'
	list icmp_type 'packet-too-big'
	list icmp_type 'time-exceeded'
	list icmp_type 'bad-header'
	list icmp_type 'unknown-header-type'
	option limit '1000/sec'
	option target 'ACCEPT'
	option src 'service'

config include
	option path '/etc/firewall.user'

config rule
	option enabled '1'
	option target 'ACCEPT'
	option name 'Allow SSH'
	option proto 'tcp'
	option dest_port '22'
	option src 'service'

config rule
	option src 'service'
	option name 'Allow service -> http LAN'
	option proto 'tcp'
	option dest_port '80'
	option target 'ACCEPT'

config rule
	option target 'ACCEPT'
	option src 'service'
	option name 'Allow service -> https LAN'
	option proto 'tcp'
	option dest_port '443'

config forwarding
	option dest 'lan'
	option src 'service'
```

# cat /etc/config/dhcp
```bash
config dnsmasq
	option domainneeded '1'
	option boguspriv '1'
	option localise_queries '1'
	option rebind_protection '1'
	option rebind_localhost '1'
	option local '/lan/'
	option domain 'lan'
	option expandhosts '1'
	option readethers '1'
	option leasefile '/tmp/dhcp.leases'
	option resolvfile '/tmp/resolv.conf.auto'
	option localservice '1'
	option nonwildcard '0'

config dhcp 'lan'
	option interface 'lan'
	option ignore '1'

config odhcpd 'odhcpd'
	option maindhcp '0'
	option leasefile '/tmp/hosts/odhcpd'
	option leasetrigger '/usr/sbin/odhcpd-update'

config dhcp 'service'
	option leasetime '12h'
	option interface 'service'
	option start '2'
	option limit '10'
```

# cat /etc/config/system
```bash
config system
	option ttylogin '0'
	option log_size '64'
	option urandom_seed '0'
	option hostname 'Kimax-U35WF'
	option zonename 'America/Sao Paulo'
	option timezone 'BRT3BRST,M10.3.0/0,M2.3.0/0'
	option log_proto 'udp'
	option conloglevel '8'
	option cronloglevel '8'

config timeserver 'ntp'
	option enabled '1'
	list server '0.lede.pool.ntp.org'
	list server '1.lede.pool.ntp.org'
	list server '2.lede.pool.ntp.org'
	list server '3.lede.pool.ntp.org'

config led 'led_wifi_led'
	option name 'wifi'
	option sysfs 'u35wf:blue:wifi'
	option trigger 'netdev'
	option mode 'link tx rx'
	option dev 'wlan0'

config led 'led_eth'
	option name 'eth'
	option sysfs 'u35wf:green:eth'
	option trigger 'netdev'
	option mode 'link tx rx'
	option dev 'eth'
```

# cat /etc/config/fstab
```bash
config 'global'
	option	anon_swap	'0'
	option	anon_mount	'0'
	option	auto_swap	'1'
	option	auto_mount	'1'
	option	delay_root	'5'
	option	check_fs	'0'

config 'mount'
	option	target	'/mnt/sda'
	option	uuid	'1f2d9fdc-c0f9-46fe-ad34-cc25278648b2'
	option	enabled	'0'
```