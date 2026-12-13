---
api_specs:
- filename: transportial-com-openapi-generated.yml
  format: yaml
  label: Transportial API
  slug: transportial-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transportial-com/openapi/_ae-authored/transportial-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: transportial.com
  spf: true
hosts:
- cert_expires: Feb 12 01:23:23 2027 GMT
  host: transportial.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transportial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transportial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Transportial
provider_slug: transportial-com
slug: transportial-com-domain-security
source_filename: transportial-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transportial.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:23:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: transportial.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transportial-com/security/transportial-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Transport
- Logistics
- TMS
- Software-as-a-Service
---
