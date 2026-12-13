---
api_specs:
- filename: godric-io-openapi-generated.yml
  format: yaml
  label: Godric API
  slug: godric-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/godric-io/openapi/_ae-authored/godric-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: godric.io
  spf: true
hosts:
- cert_expires: Jan 31 23:06:25 2027 GMT
  host: godric.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Godric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Godric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Godric
provider_slug: godric-io
slug: godric-io-domain-security
source_filename: godric-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: godric.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:06:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: godric.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/godric-io/security/godric-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Bitcoin
- Market Data
- Cryptocurrency
- Analytics
---
