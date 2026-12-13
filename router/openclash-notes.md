# Bypass router / OpenClash notes

Snapshot of structure only — no credentials, no subscription links, no keys.
Last updated: 2026-12-13.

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

## PassWall2 备份（2026-12-13 新增）

- 旁路由 iStoreOS 上 PassWall2 平时关闭待命，OpenClash 为主力；两者不能同时启用。
- PassWall2 内含 SSRDOG 存量节点、玉兔订阅，以及手动导入的 RackNerd-CF-Tunnel 隧道节点（手动节点，订阅更新不会冲掉）。
- 隧道地址变化时，路由器看门狗自动同步 OpenClash 与 PassWall2 两边，不存旧地址。
- SSRDOG 订阅域名已失效，PassWall2 里的 SSRDOG 节点为存量导入、不会自动更新；节点大改时手动同步。
- PassWall2 为默认分流规则，只作 OpenClash 故障时的临时救急，不替代 OpenClash 的精细规则（Talkatone、Google 美国出口、Bybit 台湾等）。
- 切换步骤：停 OpenClash → 进 PassWall2 确认节点 → 优先 SSRDOG 台湾/美国节点，SSRDOG 全塌时选 RackNerd-CF-Tunnel → 启用 PassWall2 并验证上网。切回时反向操作，验证 OpenClash 的 SSRDOG 组选中 SSRDOG-FB。
- 本节只记结构，不含密码、令牌、订阅链接、隧道地址或密钥。
