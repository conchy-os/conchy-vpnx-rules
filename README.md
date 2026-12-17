# conchy-vpnx-rules

Community-maintained routing overlays and Zapret2 DPI-bypass strategies for [conchy-vpnx](https://github.com/conchy-os/conchy-vpnx) on Conchy OS.

## Architecture: 3-Layer Rule Merging

`conchy-vpnx` builds the final Mihomo configuration by merging three ordered layers (see `crates/core/src/merge.rs`):

```text
Layer 1: Subscription profile   (base proxies, proxy-groups, provider rules & MATCH)
Layer 2: Community overlays     (this repo: overlay.yaml, optional overlays/dpi-direct.yaml)
Layer 3: User local/remote      (~/.config/conchy-vpnx/overlay.yaml — highest priority)
```

- **`rule-providers`** are deep-merged across layers.
- **`prepend-rules`** from each overlay are placed *ahead* of earlier layers' rules, so community direct/game rules take precedence over a subscription's default catch-all, while your personal `overlay.yaml` always wins last.
- Every rule in this repository targets built-in `DIRECT`, so it works cleanly regardless of what proxy group name your VPN subscription uses (`Proxy`, `PROXY`, `Auto`, etc.) — everything not matched here falls through to your subscription's proxy policy.

## What's Inside

| File | Purpose |
| --- | --- |
| [`overlay.yaml`](overlay.yaml) | Default community overlay: routes LAN, Russian domestic services/banks/CDNs, and games to `DIRECT`; everything else falls through to your VPN proxy. |
| [`overlays/dpi-direct.yaml`](overlays/dpi-direct.yaml) | Optional companion overlay for **Zapret2 mode**: routes DPI-throttled but geo-accessible services (YouTube, Discord) to `DIRECT` so `nfqws2` handles them at full ISP speed without burning VPN bandwidth. |
| [`zapret-strategies.toml`](zapret-strategies.toml) | Curated presets of `nfqws2` (`bol-van/zapret2`) Lua desync strategies for Russian ISPs (TLS ClientHello split/disorder/fake + QUIC fake). |

## How `.mrs` & 3-Layer Game Detection Work

1. **Fast binary `.mrs` rule-sets** (`format: mrs`) from `legiz-ru/mihomo-rule-sets` and `MetaCubeX/meta-rules-dat` load in milliseconds with minimal memory compared to plain-text domain lists.
2. **3-layer universal game detection (`DIRECT`)** keeps gaming latency low without maintaining thousands of individual game domains:
   - **Layer A — Domain `.mrs` sets**: Steam, Epic Games, Blizzard/Battle.net, Riot, EA, Ubisoft, GOG, and `category-games`.
   - **Layer B — Universal Linux game path regex**: matches processes launched from `steamapps/common`, `Heroic/Games`, `Lutris`, `Games/`, `PortProton`, and `bottles/drive_c`.
   - **Layer C — Game runtime process names**: `gamescope`, `reaper`, `dota2`, `cs2`.

## Usage with `conchy-vpnx`

Add the community overlay URL in your `conchy-vpnx` configuration (`vpnx.kdl` or via `conchy-vpnx` CLI):

- Default overlay:
  `https://raw.githubusercontent.com/conchy-os/conchy-vpnx-rules/main/overlay.yaml`
- Optional Zapret2 companion overlay (when `nfqws2` is enabled):
  `https://raw.githubusercontent.com/conchy-os/conchy-vpnx-rules/main/overlays/dpi-direct.yaml`

## Contributing

Pull requests are welcome!

1. Keep every rule **100% public and generic** — never submit personal domains, private VPS IPs, subscription URLs, UUIDs, tokens, or credentials.
2. Prefer binary `.mrs` rule-providers over long lists of individual domains when an upstream set exists.
3. Use `prepend-rules` (not `rules`) so overlays compose cleanly with `conchy-vpnx`.
4. All PRs are automatically checked by `.github/workflows/validate.yml` for YAML/TOML syntax and accidental secret/IP leaks.
