---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nyshex.com
  spf: true
hosts:
- cert_expires: Feb 13 00:06:34 2027 GMT
  host: nyshex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NYSHEX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NYSHEX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NYSHEX
provider_slug: nyshex
slug: nyshex-domain-security
source_filename: nyshex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nyshex.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:06:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nyshex.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nyshex/security/nyshex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Supply Chain Software
- Ocean Freight
- Market Intelligence
- Rate Intelligence
- Freight Indices
- Risk Management
- Shippers
- Carrier
---
