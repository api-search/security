---
api_specs:
- filename: stuart-openapi-generated.yml
  format: yaml
  label: Stuart API
  slug: stuart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuart/openapi/_ae-authored/stuart-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stuart.com
  spf: true
hosts:
- cert_expires: Jan 23 03:13:48 2027 GMT
  host: stuart.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stuart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stuart, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stuart
provider_slug: stuart
slug: stuart-domain-security
source_filename: stuart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stuart.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stuart.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stuart/security/stuart-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Delivery
- Logistics
- E-Commerce
---
