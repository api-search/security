---
api_specs:
- filename: f13-openapi-generated.yml
  format: yaml
  label: F13 API
  slug: f13-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f13/openapi/_ae-authored/f13-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: f13.com
  spf: true
hosts:
- cert_expires: Feb  5 08:09:27 2027 GMT
  host: www.f13.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  2 05:34:26 2027 GMT
  host: docs.f13.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 13 08:14:32 2027 GMT
  host: api.f13.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: F13 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for F13, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: F13
provider_slug: f13
slug: f13-domain-security
source_filename: f13-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.f13.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 08:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.f13.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:34:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.f13.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 08:14:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: f13.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/f13/security/f13-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- Vector Graphics
- SVG
- Data Visualization
- Image Generation
---
