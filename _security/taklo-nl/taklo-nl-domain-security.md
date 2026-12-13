---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: taklo.nl
  spf: true
hosts:
- cert_expires: Feb  2 06:38:16 2027 GMT
  host: taklo.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taklo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taklo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Taklo
provider_slug: taklo-nl
slug: taklo-nl-domain-security
source_filename: taklo-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taklo.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:38:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: taklo.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taklo-nl/security/taklo-nl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Telephony
- Software-as-a-Service
- Business Services
- Netherlands
---
