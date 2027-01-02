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
  domain: omnio.com
  spf: true
hosts:
- cert_expires: Feb  6 15:31:35 2027 GMT
  host: omnio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Omnio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Omnio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Omnio
provider_slug: omnio
slug: omnio-domain-security
source_filename: omnio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: omnio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:31:35 2027 GMT\n  hsts: false\ndomains:\n- domain: omnio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/omnio/security/omnio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Home Warranty
- Concierge Service
- Luxury Homes
- Florida
- Maintenance
---
