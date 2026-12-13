---
api_specs:
- filename: recoverytlv-co-il-api-openapi.json
  format: json
  label: Recovery TLV Static Clinical Data API API
  slug: recovery-tlv-static-clinical-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recoverytlv-co-il/openapi/_original/recoverytlv-co-il-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: recoverytlv.co.il
  spf: true
hosts:
- cert_expires: Jan 12 15:25:14 2027 GMT
  host: recoverytlv.co.il
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Recovery TLV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recovery TLV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Recovery TLV
provider_slug: recoverytlv-co-il
slug: recoverytlv-co-il-domain-security
source_filename: recoverytlv-co-il-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recoverytlv.co.il\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 15:25:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: recoverytlv.co.il\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recoverytlv-co-il/security/recoverytlv-co-il-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Physiotherapy
- Rehabilitation
- Tel-Aviv
---
