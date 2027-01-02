---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: moto-way.com
  spf: true
hosts:
- cert_expires: Dec 21 09:33:37 2026 GMT
  host: moto-way.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moto Way Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moto Way, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Moto Way
provider_slug: moto-way
slug: moto-way-domain-security
source_filename: moto-way-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moto-way.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 21 09:33:37 2026 GMT\n  hsts: false\ndomains:\n- domain: moto-way.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moto-way/security/moto-way-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Mobility
- Transportation
- Fleet Management
- API Platform
---
