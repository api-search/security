---
api_specs:
- filename: ab-tasty-activate-api-openapi.yml
  format: yaml
  label: AB Tasty Activate API
  slug: ab-tasty-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab-tasty/openapi/ab-tasty-activate-api-openapi.yml
- filename: ab-tasty-campaigns-api-openapi.yml
  format: yaml
  label: AB Tasty Campaigns API
  slug: ab-tasty-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab-tasty/openapi/ab-tasty-campaigns-api-openapi.yml
- filename: ab-tasty-environments-api-openapi.yml
  format: yaml
  label: AB Tasty Environments API
  slug: ab-tasty-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ab-tasty/openapi/ab-tasty-environments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abtasty.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 14:07:53 2027 GMT
  host: www.abtasty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: developers.abtasty.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 13:42:24 2027 GMT
  host: docs.abtasty.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AB Tasty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AB Tasty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AB Tasty
provider_slug: ab-tasty
slug: ab-tasty-domain-security
source_filename: ab-tasty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abtasty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:07:53 2027 GMT\n  hsts: null\n- host: developers.abtasty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.abtasty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:42:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: abtasty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ab-tasty/security/ab-tasty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Aggregation
- Experimentation
- Feature Flags
- Personalization
- A/B Testing
---
