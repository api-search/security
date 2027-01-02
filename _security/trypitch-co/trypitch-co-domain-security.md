---
api_specs:
- filename: trypitch-co-credits-api-openapi.yml
  format: yaml
  label: TryPitch Credits API
  slug: trypitch-co-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-credits-api-openapi.yml
- filename: trypitch-co-pricing-api-openapi.yml
  format: yaml
  label: TryPitch Pricing API
  slug: trypitch-co-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-pricing-api-openapi.yml
- filename: trypitch-co-projects-api-openapi.yml
  format: yaml
  label: TryPitch Projects API
  slug: trypitch-co-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypitch-co/openapi/trypitch-co-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trypitch.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 10:20:11 2027 GMT
  host: trypitch.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 12:22:53 2027 GMT
  host: api.trypitch.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TryPitch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TryPitch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TryPitch
provider_slug: trypitch-co
slug: trypitch-co-domain-security
source_filename: trypitch-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trypitch.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:20:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trypitch.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:22:53 2027 GMT\n  hsts: null\ndomains:\n- domain: trypitch.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trypitch-co/security/trypitch-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Video
- Marketing
- Automation
- Startups
---
