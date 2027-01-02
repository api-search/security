---
api_specs:
- filename: autopass-locations-api-openapi.yml
  format: yaml
  label: Autopass Locations API
  slug: autopass-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopass/openapi/autopass-locations-api-openapi.yml
- filename: autopass-orders-api-openapi.yml
  format: yaml
  label: Autopass Orders API
  slug: autopass-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopass/openapi/autopass-orders-api-openapi.yml
- filename: autopass-sessions-api-openapi.yml
  format: yaml
  label: Autopass Sessions API
  slug: autopass-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopass/openapi/autopass-sessions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autopass.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 15:02:16 2027 GMT
  host: en.autopass.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 04:40:59 2027 GMT
  host: docs.autopass.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Dec 31 23:59:59 2026 GMT
  host: api.autopass.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Autopass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autopass, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Autopass
provider_slug: autopass
slug: autopass-domain-security
source_filename: autopass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: en.autopass.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.autopass.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:40:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.autopass.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autopass.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n \
  \ dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autopass/security/autopass-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobility
- Parking
- Payments
- Automotive
- Financial Services
- OAuth
- Taiwan
- Authentication
---
