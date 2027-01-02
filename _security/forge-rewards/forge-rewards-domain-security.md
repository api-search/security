---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: joinforge.app
  spf: true
hosts:
- cert_expires: Jan 28 11:21:47 2027 GMT
  host: www.joinforge.app
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Forge Rewards Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forge Rewards, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Forge Rewards
provider_slug: forge-rewards
slug: forge-rewards-domain-security
source_filename: forge-rewards-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joinforge.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:21:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: joinforge.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forge-rewards/security/forge-rewards-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
