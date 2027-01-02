---
api_specs:
- filename: parkypass-com-live-api-openapi.yml
  format: yaml
  label: Parky Live API
  slug: parkypass-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-live-api-openapi.yml
- filename: parkypass-com-meta-api-openapi.yml
  format: yaml
  label: Parky Meta API
  slug: parkypass-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-meta-api-openapi.yml
- filename: parkypass-com-parks-api-openapi.yml
  format: yaml
  label: Parky Parks API
  slug: parkypass-com-parks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-parks-api-openapi.yml
- filename: parkypass-com-resorts-api-openapi.yml
  format: yaml
  label: Parky Resorts API
  slug: parkypass-com-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-resorts-api-openapi.yml
- filename: parkypass-com-rides-api-openapi.yml
  format: yaml
  label: Parky Rides API
  slug: parkypass-com-rides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-rides-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parkypass.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 05:46:55 2027 GMT
  host: parkypass.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 10:17:27 2027 GMT
  host: api.parkypass.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Parky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parky, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Parky
provider_slug: parkypass-com
slug: parkypass-com-domain-security
source_filename: parkypass-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parkypass.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:46:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.parkypass.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:17:27 2027 GMT\n  hsts: false\ndomains:\n- domain: parkypass.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parkypass-com/security/parkypass-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Theme Park
- Mobile App
- Travel
- Disney
- Universal
---
