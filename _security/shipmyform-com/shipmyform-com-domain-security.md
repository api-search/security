---
api_specs:
- filename: shipmyform-com-openapi-generated.yml
  format: yaml
  label: ShipMyForm API
  slug: shipmyform-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmyform-com/openapi/_ae-authored/shipmyform-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: shipmyform.com
  spf: true
hosts:
- cert_expires: Jan 26 22:17:45 2027 GMT
  host: shipmyform.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ShipMyForm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShipMyForm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShipMyForm
provider_slug: shipmyform-com
slug: shipmyform-com-domain-security
source_filename: shipmyform-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shipmyform.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:17:45 2027 GMT\n  hsts: false\ndomains:\n- domain: shipmyform.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shipmyform-com/security/shipmyform-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Form Backend
- Static Sites
- No-Code
- Webhook
- Integration
---
