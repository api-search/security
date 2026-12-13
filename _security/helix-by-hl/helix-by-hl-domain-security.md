---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: tifin.com
  spf: true
hosts:
- cert_expires: Jan 28 19:55:15 2027 GMT
  host: tifin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Helix by HL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Helix by HL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Helix by HL
provider_slug: helix-by-hl
slug: helix-by-hl-domain-security
source_filename: helix-by-hl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tifin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:55:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tifin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/helix-by-hl/security/helix-by-hl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Wealth Management
- Artificial Intelligence
- Private Markets
- Investment Tools
- Company
---
