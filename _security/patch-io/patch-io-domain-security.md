---
api_specs:
- filename: patch-io-order-line-items-api-openapi.yml
  format: yaml
  label: Patch Order Line Items API
  slug: patch-io-order-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patch-io/openapi/patch-io-order-line-items-api-openapi.yml
- filename: patch-io-orders-api-openapi.yml
  format: yaml
  label: Patch Orders API
  slug: patch-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patch-io/openapi/patch-io-orders-api-openapi.yml
- filename: patch-io-projects-api-openapi.yml
  format: yaml
  label: Patch Projects API
  slug: patch-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patch-io/openapi/patch-io-projects-api-openapi.yml
- filename: patch-io-technology-types-api-openapi.yml
  format: yaml
  label: Patch Technology Types API
  slug: patch-io-technology-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patch-io/openapi/patch-io-technology-types-api-openapi.yml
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
  domain: patch.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - salesforce
hosts:
- cert_expires: Feb 23 22:39:07 2027 GMT
  host: www.patch.io
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May  9 23:59:59 2027 GMT
  host: docs.patch.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: api.patch.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Patch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patch, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Patch
provider_slug: patch-io
slug: patch-io-domain-security
source_filename: patch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.patch.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:39:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.patch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\n- host: api.patch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: patch.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - salesforce\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/patch-io/security/patch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Climate
- Carbon Credits
- Carbon Removal
- Offsets
- API-First
- Embedded Climate
- Marketplace
- Sustainability
- OpenAPI
- SDK
---
