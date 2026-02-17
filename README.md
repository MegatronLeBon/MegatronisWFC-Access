# MegatronisWFC Access

A lightweight custom DNS server that redirects legacy Nintendo Wi-Fi Connection (WFC) domains to MegatronisWFC, making old DS games playable again over the internet.

Perfect for playing Mario Kart Wii, Super Smash Bros. Brawl, Pokémon games, and many other titles that used Nintendo WFC / GameSpy servers — now defunct.

## Features

- Redirects legacy Nintendo domains to MegatronisWFC
- Supports both **ZeroTier** and **Radmin VPN** networks
- Real-time dashboard showing:
  - Live DNS requests
  - Redirect statistics
  - Connected clients
  - Uptime
- Runs on port 53 (standard DNS port)
- Lightweight and easy to package as a standalone executable

## Supported Games / Domains

Currently redirects the following domains:

- `nintendowifi.net`
- `gamespy.com`
- `nintendo.net`
- `cfh.wapp.wii.com`
- `conntest.nintendowifi.net`
- `naswii.nintendowifi.net`
- `nas.nintendowifi.net`

(and any subdomains)
