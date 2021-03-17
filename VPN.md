See [tools/vpn/wireguard](https://github.com/mupif/mupif/tree/dev/tools/vpn/wireguard) for a complete runnable example.

# Notes

Use https://www.wireguardconfig.com/ to generate config (with sufficient number of peers):

* Endpoint is where the clients connect to (public IP : port)
* `eth0` in Post-Up and Post-Down rule must be changed so that it matches the public interface on the server (e.g. `ens192` instead of `eth0`)
* CIDR can be e.g. 192.168.132.0/24
* Client Allowed IPs should be restricted to the CIRDS (192.168.132.0/24, for example) so that unrelated traffic is not routed through the VPN

 Download the configurations as zip.

Both server and clients must install wireguard itself. Check that both have IP(v4) forwarding enabled with `sysctl net.ipv4.ip_forward`.

* On Debian/Ubuntu, `apt-get install wireguard` (on Raspbian, install from debian unstable, see https://wireguard.how/server/raspbian/ — must also install linux-headers so that wireguard module is built)

## Server
* copy server config to `/etc/wireguard/wg-mupif.conf` (the name is not important, the network interface will be called the same)
* run `wg-quick up wg-mupif`:
  ```
  [#] ip link add wg-mupif type wireguard
  [#] wg setconf wg-mupif /dev/fd/63
  [#] ip -4 address add 192.168.132.1/24 dev wg-mupif
  [#] ip link set mtu 1420 up dev wg-mupif
  [#] iptables -A FORWARD -i wg-mupif -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
  ```

* check UDP connectivity from outside with `nc -z -v -u endpoint-address endpoint-port`

## Client
* copy peer config to `/etc/wireguard/wg-mupif1.conf`
* run `wg-quick up wg-mupif1`
   ```
   [#] ip link add wg-mupif1 type wireguard
   [#] wg setconf wg-mupif1 /dev/fd/63
   [#] ip -4 address add 192.168.132.2/24 dev wg-mupif1
   [#] ip link set mtu 1420 up dev wg-mupif1
   [#] wg set wg-mupif1 fwmark 51820
   [#] ip -6 route add ::/0 dev wg-mupif1 table 51820
   [#] ip -6 rule add not fwmark 51820 table 51820
   [#] ip -6 rule add table main suppress_prefixlength 0
   [#] ip6tables-restore -n
   [#] ip -4 route add 0.0.0.0/0 dev wg-mupif1 table 51820
   [#] ip -4 rule add not fwmark 51820 table 51820
   [#] ip -4 rule add table main suppress_prefixlength 0
   [#] sysctl -q net.ipv4.conf.all.src_valid_mark=1
   [#] iptables-restore -n
   ```