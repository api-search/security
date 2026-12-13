---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: acmesolar.in
  spf: true
hosts:
- cert_expires: Jan 12 13:35:25 2027 GMT
  host: acmesolar.in
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Acme In Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Acme In, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Acme In
provider_slug: acme-in
slug: acme-in-domain-security
source_filename: acme-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acmesolar.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 13:35:25 2027 GMT\n  hsts: false\ndomains:\n- domain: acmesolar.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acme-in/security/acme-in-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Solar
- Energy
- Renewables
- Technology
---
