---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: getquid.com
  spf: true
hosts:
- cert_expires: Jan 25 20:01:07 2027 GMT
  host: getquid.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Getquid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Getquid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Getquid
provider_slug: getquid
slug: getquid-domain-security
source_filename: getquid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getquid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:01:07 2027 GMT\n  hsts: false\ndomains:\n- domain: getquid.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getquid/security/getquid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Pre‑IPO financing
- Equity liquidity
- Stock option loans
---
