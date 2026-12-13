---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zeroacquire.com
  spf: true
hosts:
- cert_expires: Feb 15 17:36:08 2027 GMT
  host: zeroacquire.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZeroAcquire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZeroAcquire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ZeroAcquire
provider_slug: zeroacquire-com
slug: zeroacquire-com-domain-security
source_filename: zeroacquire-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeroacquire.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 17:36:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zeroacquire.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeroacquire-com/security/zeroacquire-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Startups
- Acquisition
- Funding
- Software-as-a-Service
---
