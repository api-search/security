---
api_specs:
- filename: voa-health-authentication-api-openapi.yml
  format: yaml
  label: VOA Health Authentication API
  slug: voa-health-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voa-health/openapi/voa-health-authentication-api-openapi.yml
- filename: voa-health-rnds-api-openapi.yml
  format: yaml
  label: VOA Health RNDS API
  slug: voa-health-rnds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voa-health/openapi/voa-health-rnds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voa.health
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 10:33:42 2027 GMT
  host: voa.health
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 02:18:54 2027 GMT
  host: docs.voa.health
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
- cert_expires: Mar 15 21:03:32 2027 GMT
  host: api.voa.health
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VOA Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VOA Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VOA Health
provider_slug: voa-health
slug: voa-health-domain-security
source_filename: voa-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voa.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:33:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.voa.health\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 02:18:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.voa.health\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 21:03:32 2027 GMT\n  hsts: null\ndomains:\n- domain: voa.health\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voa-health/security/voa-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Healthcare
- Clinical Documentation
- Electronic Health Records
- FHIR
- RNDS
- Artificial Intelligence
- Brazil
---
