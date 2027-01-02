---
name: Cypher VPN
description: No-account VPN paid for only in cryptocurrency, including Monero. A random key replaces the login, and connections use VLESS/Reality or AmneziaWG for networks that block plain WireGuard.
website: https://cyphervpn.net
jurisdiction: PA
domain: cyphervpn.net
criteria:
  open_source:
    answer: no
    note: Closed source. The service ships no app of its own; connections use the separate open-source AmneziaWG and VLESS clients.
  no_trackers:
    answer: yes
    evidence: https://cyphervpn.net/privacy
    note: No third-party analytics or requests. Page counting runs on the operator's own server, with the address and browser hashed under a key replaced daily, and Do Not Track is honoured.
  no_ads:
    answer: yes
    evidence: https://cyphervpn.net/pricing
    note: Funded by prepaid plans. No ads.
  independent_audit:
    answer: no
    note: No independent audit is published.
  no_logs_audited:
    answer: partial
    evidence: https://cyphervpn.net/privacy
    note: A no-logs policy is published that also names its two exceptions, an in-memory plan counter and a payment reference deleted after crediting. It has not been independently audited.
  anonymous_payment:
    answer: yes
    evidence: https://cyphervpn.net/pricing
    note: No email, name or account is asked for; the key issued at checkout is the whole login, and Monero is accepted alongside BTC, USDT, TON, SOL and ETH.
  open_source_clients:
    answer: yes
    evidence: https://cyphervpn.net/setup
    note: The setup guides use the official AmneziaVPN, Hiddify, Streisand and v2rayBox clients, which are open source.
  modern_protocols:
    answer: yes
    evidence: https://cyphervpn.net/setup
    note: AmneziaWG, an obfuscated WireGuard, and VLESS/Reality are supported. Plain WireGuard is deliberately not offered.
  transparency_report:
    answer: partial
    evidence: https://cyphervpn.net/servers
    note: A warrant canary is published and dated monthly, and the privacy policy states how data requests are answered. No request counts are published.
  user_notice:
    answer: no
    note: No published policy on notifying users about data requests.
---
