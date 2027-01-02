---
api_specs:
- filename: flexwash-openapi-generated.yml
  format: yaml
  label: FlexWash API
  slug: flexwash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexwash/openapi/_ae-authored/flexwash-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flexwash.com
  spf: false
hosts:
- cert_expires: Feb 12 01:03:25 2027 GMT
  host: www.flexwash.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FlexWash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlexWash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present.'
provider_name: FlexWash
provider_slug: flexwash
slug: flexwash-domain-security
source_filename: flexwash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flexwash.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:03:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flexwash.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flexwash/security/flexwash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Car Wash
- Point-of-Sale
- CRM
- Artificial Intelligence
---
