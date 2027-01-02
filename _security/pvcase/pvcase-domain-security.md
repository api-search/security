---
api_specs:
- filename: pvcase-asset-api-openapi.yml
  format: yaml
  label: PVcase Asset API
  slug: pvcase-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pvcase/openapi/pvcase-asset-api-openapi.yml
- filename: pvcase-company-api-openapi.yml
  format: yaml
  label: PVcase Company API
  slug: pvcase-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pvcase/openapi/pvcase-company-api-openapi.yml
- filename: pvcase-project-api-openapi.yml
  format: yaml
  label: PVcase Project API
  slug: pvcase-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pvcase/openapi/pvcase-project-api-openapi.yml
- filename: pvcase-team-api-openapi.yml
  format: yaml
  label: PVcase Team API
  slug: pvcase-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pvcase/openapi/pvcase-team-api-openapi.yml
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
  domain: pvcase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 31 16:07:37 2027 GMT
  host: pvcase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: pvcase-prospect.gitbook.io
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
- host: core-v1.carbon.prod.andersonopt.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PVcase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PVcase, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PVcase
provider_slug: pvcase
slug: pvcase-domain-security
source_filename: pvcase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pvcase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:07:37 2027 GMT\n  hsts: false\n- host: pvcase-prospect.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: core-v1.carbon.prod.andersonopt.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pvcase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pvcase/security/pvcase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Solar
- Energy
- Renewable Energy
- Photovoltaics
- Geospatial
- Site Selection
- Engineering Design
- Simulation
- Project Development
- CAD
---
