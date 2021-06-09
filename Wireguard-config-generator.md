Script to incrementally generate wireguard config files for the hub (the central node, endpoint, VPN server) and clients: https://github.com/burghardt/easy-wg-quick .

Pros:
* simple and gets the work done.

Cons:
* uses an idiosyncratic configuration where each option is a separate file
* generates IPv6 addresses in the VPN, when the hub supports that (useless, but perhaps also harmless); this can be worked around by redefining  `check_if_ipv6_is_enabled(){ return 1 }` inside the script.

One could write a cleaner script in Python with a single config file in a few hours, following the internals of easy-wg-quick.

How to use easy-wg-config:

```bash
###
### get it
###
wget https://raw.githubusercontent.com/burghardt/easy-wg-quick/master/easy-wg-quick
chmod +x easy-wg-quick
###
### initial configuration
###
# set interface and address to use for the endpoint
echo eth123 > extnetif.txt
echo 11.11.23.34 > extnetip.txt
# set port number on the hub
echo 11111 > portno.txt
# set IP range
echo "192.168.132." > intnetaddress.txt
echo /24 > intnetmask.txt
# maybe not needed?
echo "192.168.132.1" > intnetdns.txt
# only route VPN traffic through the VPN
echo 192.168.132.0/24 > intnetallowedips.txt
# don't set iptables on the hub automatically (no NAT, anyway)
echo none > fwtype.txt
# don't fiddle with ipv4 forwarding on/off on the hub
echo none > sysctltype.txt
###
### generate config
###
# this will generate keys, create wghub.conf (for the endpoint) and wgclient_ctu01.conf (for the client)
./easy-wg-quick ctu01
# this will append ctu02 to wghub.conf and create wgclient_ctu02.conf
./easy-wg-quick ctu02
# and so on
```

# Debian buster (10)

Add debian-backports and pin it; thorough instructions [here](https://wireguard.how/server/debian/).

Our generator need python 3.8; create new conda environment [here](https://stackoverflow.com/a/52035787/761090)
```bash
$ conda create -n musicode python=3.8.1
$ conda activate musicode
```
Run wireguard (use `modprobe wireguard` to check that the module is compiled correctly from DKMS — no message is OK); run `apt install linux-headers-$(uname -r)` to make sure current headers are installed:

```bash
systemctl enable wg-quick@musicode.service
systemctl start wg-quick@musicode.service
```
