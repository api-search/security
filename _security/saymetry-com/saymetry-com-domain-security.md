---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: saymetry.com
  spf: true
hosts:
- cert_expires: Jan 19 15:27:04 2027 GMT
  host: saymetry.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Saymetry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saymetry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Saymetry
provider_slug: saymetry-com
slug: saymetry-com-domain-security
source_filename: saymetry-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saymetry.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:27:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saymetry.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saymetry-com/security/saymetry-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Visibility
- Measurements
- Analytics
- Marketing
- Software-as-a-Service
---
