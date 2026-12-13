---
api_specs:
- filename: speccapture-com-openapi-generated.yml
  format: yaml
  label: SpecCapture API
  slug: speccapture-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speccapture-com/openapi/_ae-authored/speccapture-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: speccapture.com
  spf: true
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: speccapture.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SpecCapture Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpecCapture, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SpecCapture
provider_slug: speccapture-com
slug: speccapture-com-domain-security
source_filename: speccapture-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speccapture.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\ndomains:\n- domain: speccapture.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speccapture-com/security/speccapture-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Engineering Drawings
- Parts lists
---
