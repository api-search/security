---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dirac.com
  spf: true
hosts:
- cert_expires: Feb  1 14:07:25 2027 GMT
  host: www.dirac.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dirac Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dirac, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dirac
provider_slug: dirac
slug: dirac-domain-security
source_filename: dirac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dirac.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:07:25 2027 GMT\n  hsts: null\ndomains:\n- domain: dirac.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dirac/security/dirac-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Audio Optimization
- Room Correction
- Bass Control
- Automotive
- OEM
- Software
---
