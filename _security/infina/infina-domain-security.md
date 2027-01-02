---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: infina.vn
  spf: true
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: infina.vn
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infina, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Infina
provider_slug: infina
slug: infina-domain-security
source_filename: infina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infina.vn\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: infina.vn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infina/security/infina-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Fintech
- Investment
- Savings
- Vietnam
- Financial Services
---
