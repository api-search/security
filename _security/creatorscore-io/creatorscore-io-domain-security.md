---
api_specs:
- filename: creatorscore-io-account-api-openapi.yml
  format: yaml
  label: CreatorScore Account API
  slug: creatorscore-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-account-api-openapi.yml
- filename: creatorscore-io-background-checks-api-openapi.yml
  format: yaml
  label: CreatorScore Background Checks API
  slug: creatorscore-io-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-background-checks-api-openapi.yml
- filename: creatorscore-io-creators-api-openapi.yml
  format: yaml
  label: CreatorScore Creators API
  slug: creatorscore-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-creators-api-openapi.yml
- filename: creatorscore-io-jobs-api-openapi.yml
  format: yaml
  label: CreatorScore Jobs API
  slug: creatorscore-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-jobs-api-openapi.yml
- filename: creatorscore-io-rate-card-api-openapi.yml
  format: yaml
  label: CreatorScore Rate Card API
  slug: creatorscore-io-rate-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-rate-card-api-openapi.yml
- filename: creatorscore-io-reports-api-openapi.yml
  format: yaml
  label: CreatorScore Reports API
  slug: creatorscore-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatorscore-io/openapi/creatorscore-io-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: creatorscore.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 02:50:42 2027 GMT
  host: creatorscore.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CreatorScore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CreatorScore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CreatorScore
provider_slug: creatorscore-io
slug: creatorscore-io-domain-security
source_filename: creatorscore-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: creatorscore.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:50:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: creatorscore.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/creatorscore-io/security/creatorscore-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Influencer Marketing
- Creators
- Brand Safety
- Vetting
- Background Checks
- Trust Scores
- Attribution
- MCP
---
