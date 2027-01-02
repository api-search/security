---
api_specs:
- filename: vouched0c75-aml-api-openapi.yml
  format: yaml
  label: Vouched Aml API
  slug: vouched0c75-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-aml-api-openapi.yml
- filename: vouched0c75-crosscheck-api-openapi.yml
  format: yaml
  label: Vouched Crosscheck API
  slug: vouched0c75-crosscheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-crosscheck-api-openapi.yml
- filename: vouched0c75-dob-api-openapi.yml
  format: yaml
  label: Vouched Dob API
  slug: vouched0c75-dob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-dob-api-openapi.yml
- filename: vouched0c75-documents-api-openapi.yml
  format: yaml
  label: Vouched Documents API
  slug: vouched0c75-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-documents-api-openapi.yml
- filename: vouched0c75-invites-api-openapi.yml
  format: yaml
  label: Vouched Invites API
  slug: vouched0c75-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-invites-api-openapi.yml
- filename: vouched0c75-jobs-api-openapi.yml
  format: yaml
  label: Vouched Jobs API
  slug: vouched0c75-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-jobs-api-openapi.yml
- filename: vouched0c75-ssn-api-openapi.yml
  format: yaml
  label: Vouched Ssn API
  slug: vouched0c75-ssn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-ssn-api-openapi.yml
- filename: vouched0c75-tin-api-openapi.yml
  format: yaml
  label: Vouched Tin API
  slug: vouched0c75-tin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vouched0c75/openapi/vouched0c75-tin-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vouched.id
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jan 29 14:58:53 2027 GMT
  host: www.vouched.id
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vouched Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vouched, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vouched
provider_slug: vouched0c75
slug: vouched0c75-domain-security
source_filename: vouched0c75-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vouched.id\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:58:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vouched.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vouched0c75/security/vouched0c75-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Verification
- KYA
- Platform
---
