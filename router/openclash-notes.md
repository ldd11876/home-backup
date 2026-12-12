# Bypass router / OpenClash notes

Snapshot of structure only — no credentials, no subscription links, no keys.
Last updated: 2026-12-12.

## Topology
- Modem (China Mobile) -> main router 192.168.0.1 (IPv6 + prefix delegation on)
- Bypass router 192.168.0.105 (iStoreOS + OpenClash, single-arm br-lan)
- NAS 192.168.0.2 (power schedule: on 18:00, off 23:40 daily)
- Bypass users: TV stick, desktop PC, iPhone 16 Pro, OnePlus 15T (static 192.168.0.211, gateway 192.168.0.105)
- IPv6 outbound works since 2026-12-06 (modem firewall low, attack/port-scan protection off)

## OpenClash structure
- Primary: SSRDOG subscription (expires 2027-03-14, then quarterly)
- Auto-fallback groups (60s health checks, verified by entry-block simulation 2026-12-07):
  - SSRDOG-FB: Taiwan05 -> US01 -> RackNerd-CF-Tunnel
  - Talkatone-FB: Philippines01 -> RackNerd-CF-Tunnel
  - US-FB (inside US group): US01 -> US02 -> RackNerd-CF-Tunnel
- Rules: ads -> REJECT; Talkatone -> Talkatone-FB; AI + TikTok -> US group; YouTube -> SSRDOG; Bybit -> Taiwan01 (no fallback, known gap); six Google domains pinned to US group (play/accounts/payments/myaccount/play.googleapis.com/android.clients.google.com)
- Persistent edits live in custom overwrite script + custom rules list; runtime yaml regenerates on restart

## DNS
- nameserver + fallback: Cloudflare DoH; append_wan_dns off (leak fixed 2026-11-18)
- nameserver-policy -> domestic DNS (223.5.5.5 / 119.29.29.29), custom_name_policy must stay ON
- Policy suffixes (18): jd.com, 360buyimg.com, 3.cn, taobao.com, alicdn.com, tmall.com, douyin.com, amemv.com, douyinpic.com, douyinvod.com, snssdk.com, bilibili.com, hdslb.com, mting.info, lrts.me, lanrentingshu.com, xhscdn.com, yximgs.com
- Lesson: app slow on Wi-Fi but fine on mobile data -> check DNS resolution first
