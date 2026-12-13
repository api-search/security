---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: percolateapp.com
  spf: false
hosts:
- cert_expires: Jan 29 01:15:22 2027 GMT
  host: percolateapp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Percolate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Percolate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Percolate
provider_slug: percolateapp-com
slug: percolateapp-com-domain-security
source_filename: percolateapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: percolateapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:15:22 2027 GMT\n  hsts: false\ndomains:\n- domain: percolateapp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/percolateapp-com/security/percolateapp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Coffee
- iOS
- Specialty
- App
- Personalization
---
