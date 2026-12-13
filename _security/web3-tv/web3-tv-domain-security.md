---
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: web3.tv
  spf: true
hosts:
- cert_expires: Feb  3 14:02:21 2027 GMT
  host: web3.tv
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Web3.TV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Web3.TV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Web3.TV
provider_slug: web3-tv
slug: web3-tv-domain-security
source_filename: web3-tv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: web3.tv\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:02:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: web3.tv\n  dnssec: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/web3-tv/security/web3-tv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Media
- Blockchain
- Cryptocurrency
- Decentralized
- Video
---
