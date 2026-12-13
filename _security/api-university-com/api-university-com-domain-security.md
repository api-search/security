---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: api-university.com
  spf: true
hosts:
- cert_expires: Jan 21 14:18:58 2027 GMT
  host: api-university.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: API-University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API-University, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: API-University
provider_slug: api-university-com
slug: api-university-com-domain-security
source_filename: api-university-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api-university.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 14:18:58 2027 GMT\n  hsts: false\ndomains:\n- domain: api-university.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-university-com/security/api-university-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Education
- API Design
- API Security
- OAuth
- Training
- Consulting
---
