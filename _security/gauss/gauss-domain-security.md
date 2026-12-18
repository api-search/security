---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: gauss.money
  spf: true
hosts:
- cert_expires: Mar 11 06:19:52 2027 GMT
  host: gauss.money
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gauss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gauss, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gauss
provider_slug: gauss
slug: gauss-domain-security
source_filename: gauss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gauss.money\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 06:19:52 2027 GMT\n  hsts: false\ndomains:\n- domain: gauss.money\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gauss/security/gauss-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fintech
- Consumer Finance
- Credit
- Debt Management
- Credit Cards
- Personal Finance
---
