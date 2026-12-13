---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cytora.com
  spf: true
hosts:
- cert_expires: Feb 22 13:08:58 2027 GMT
  host: cytora.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  7 08:35:57 2027 GMT
  host: docs.cytora.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 19 14:59:12 2027 GMT
  host: api.cytora.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cytora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cytora, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cytora
provider_slug: cytora
slug: cytora-domain-security
source_filename: cytora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cytora.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:08:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cytora.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cytora.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 14:59:12 2027 GMT\n  hsts: null\ndomains:\n- domain: cytora.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cytora/security/cytora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- United Kingdom
- Insurtech
- Commercial Insurance
- Underwriting
- Claims
- Risk Data
- Property and Casualty
- Reinsurance
- Brokerage
- Submission Intake
- Document AI
---
