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
  domain: g.network
  spf: true
hosts:
- cert_expires: Mar  1 18:28:36 2027 GMT
  host: g.network
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: G Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for G Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: G Network
provider_slug: g-network
slug: g-network-domain-security
source_filename: g-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: g.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:28:36 2027 GMT\n  hsts: null\ndomains:\n- domain: g.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/g-network/security/g-network-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Broadband
- Internet
- United Kingdom
- Fiber
---
