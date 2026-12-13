---
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild " pki.goog"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sharpnel-trading.com
  spf: true
hosts:
- cert_expires: Jan 30 17:27:59 2027 GMT
  host: sharpnel-trading.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sharpnel Trading Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sharpnel Trading, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sharpnel Trading
provider_slug: sharpnel-trading-com
slug: sharpnel-trading-com-domain-security
source_filename: sharpnel-trading-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sharpnel-trading.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:27:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sharpnel-trading.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \" pki.goog\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sharpnel-trading-com/security/sharpnel-trading-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Market Data
- Trading Platform
- Analytics
- desktop terminal
- Options Analytics
- Prop Firms
---
