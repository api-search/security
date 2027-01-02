---
api_specs:
- filename: soh-cz-openapi.yml
  format: yaml
  label: SOH Rental API
  slug: soh-rental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soh-cz/openapi/soh-cz-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: soh.cz
  spf: true
hosts:
- cert_expires: Feb 26 12:07:13 2027 GMT
  host: www.soh.cz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SOH Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SOH, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SOH
provider_slug: soh-cz
slug: soh-cz-domain-security
source_filename: soh-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soh.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:07:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: soh.cz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soh-cz/security/soh-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Equipment Rental
- Audio
- Lighting
- Event
- MCP
- Czech Republic
---
