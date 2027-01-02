---
api_specs:
- filename: cloverly-estimates-api-openapi.yml
  format: yaml
  label: Cloverly Estimates API
  slug: cloverly-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloverly/openapi/cloverly-estimates-api-openapi.yml
- filename: cloverly-purchases-api-openapi.yml
  format: yaml
  label: Cloverly Purchases API
  slug: cloverly-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloverly/openapi/cloverly-purchases-api-openapi.yml
- filename: cloverly-offset-types-api-openapi.yml
  format: yaml
  label: Cloverly Offset Types API
  slug: cloverly-offset-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloverly/openapi/cloverly-offset-types-api-openapi.yml
- filename: cloverly-account-api-openapi.yml
  format: yaml
  label: Cloverly Account API
  slug: cloverly-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloverly/openapi/cloverly-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cloverly.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 28 15:58:30 2027 GMT
  host: www.cloverly.com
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
- cert_expires: Feb 28 16:14:04 2027 GMT
  host: cloverly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:35:20 2027 GMT
  host: docs.cloverly.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cloverly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloverly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cloverly
provider_slug: cloverly
slug: cloverly-domain-security
source_filename: cloverly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloverly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 15:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloverly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cloverly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:35:20 2027 GMT\n  hsts: null\ndomains:\n- domain: cloverly.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloverly/security/cloverly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Carbon
- Carbon Credits
- Carbon Offsets
- Catalyst
- Climate
- Climate Action
- Climate Impact X
- CIX
- Decarbonization
- ESG
- Greenhouse Gas
- Net Zero
- Project Developers
- Registries
- Sustainability
- Voluntary Carbon Market
- VCM
---
