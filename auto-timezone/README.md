# auto-timezone

Sets the system timezone from location when traveling. Hyprland has no built-in auto timezone, so this uses [automatic-timezoned](https://github.com/maxbrunet/automatic-timezoned) (AUR) on top of GeoClue.

It re-checks only on a network change (joining Wi-Fi, reconnecting), not on a timer. BeaconDB doesn't know most Wi-Fi networks, so the location usually comes from the public IP.

## Files

| File | Installs to | Why |
|---|---|---|
| `automatic-timezoned.service` | `/etc/systemd/system/` | The AUR package ships no unit. Runs as the desktop user (see agent below). |
| `geoclue-agent.service` | `~/.config/systemd/user/` | GeoClue 2.8 holds every `GetClient` until an agent registers for the caller's UID, and Hyprland runs none. The demo agent never prompts for this daemon because the config allows it. |
| `geoclue-automatic-timezoned.conf` | `/etc/geoclue/conf.d/90-automatic-timezoned.conf` | Allows the daemon in GeoClue. |
| `50-automatic-timezoned.rules` | `/etc/polkit-1/rules.d/` | Lets the user set the timezone without a password. |

## Install

```sh
yay -S automatic-timezoned
sudo cp automatic-timezoned.service /etc/systemd/system/
sudo cp geoclue-automatic-timezoned.conf /etc/geoclue/conf.d/90-automatic-timezoned.conf
sudo cp 50-automatic-timezoned.rules /etc/polkit-1/rules.d/
cp geoclue-agent.service ~/.config/systemd/user/
systemctl --user daemon-reload && systemctl --user enable --now geoclue-agent
sudo systemctl daemon-reload && sudo systemctl enable --now automatic-timezoned
```

## VPN (wg0)

Without this, connecting the VPN sets the timezone to the VPN exit's country. Add under `[Interface]` in `/etc/wireguard/wg0.conf` (not in this repo: it holds the private key), with `AllowedIPs = 0.0.0.0/0` (no `::/0`, the server has no IPv6):

```ini
# Turn IPv6 off while connected, or it leaks the real IP around the tunnel.
PostUp = sysctl -w net.ipv6.conf.all.disable_ipv6=1 net.ipv6.conf.default.disable_ipv6=1
PreDown = sysctl -w net.ipv6.conf.all.disable_ipv6=0 net.ipv6.conf.default.disable_ipv6=0
# Send geoclue's own traffic (uid 961, check with `id geoclue`) around the tunnel.
PostUp = ip rule add uidrange 961-961 lookup main pref 100
PreDown = ip rule del uidrange 961-961 lookup main pref 100 || true
```

The rule must be added in `PostUp`: wg-quick's rules take auto-assigned priorities just ahead of the first existing rule, so a standalone rule added before the tunnel comes up ends up behind them. `|| true` keeps `wg-quick down` from aborting when the rule is already gone.

## Check

```sh
timedatectl | grep 'Time zone'
journalctl -u automatic-timezoned -n 5
ip route get 49.13.72.183 uid 961          # should go via wlp0s20f3, not wg0, with the VPN up
sudo systemctl restart geoclue             # force a fresh lookup
```
