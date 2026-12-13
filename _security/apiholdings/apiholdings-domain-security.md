---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: apiholdings.in
  spf: true
hosts:
- cert_expires: Feb 14 06:31:47 2027 GMT
  host: apiholdings.in
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: API Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API Holdings, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: API Holdings
provider_slug: apiholdings
slug: apiholdings-domain-security
source_filename: apiholdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apiholdings.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:31:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: apiholdings.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apiholdings/security/apiholdings-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Digital Health
- Pharmacy
- Diagnostics
- India
- Holding Company
- MCP
---
