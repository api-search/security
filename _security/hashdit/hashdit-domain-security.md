---
api_specs:
- filename: hashdit-address-intelligence-api-openapi.yml
  format: yaml
  label: HashDit Address Intelligence API
  slug: hashdit-address-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-address-intelligence-api-openapi.yml
- filename: hashdit-domain-security-api-openapi.yml
  format: yaml
  label: HashDit Domain Security API
  slug: hashdit-domain-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-domain-security-api-openapi.yml
- filename: hashdit-signature-security-api-openapi.yml
  format: yaml
  label: HashDit Signature Security API
  slug: hashdit-signature-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-signature-security-api-openapi.yml
- filename: hashdit-simulation-api-openapi.yml
  format: yaml
  label: HashDit Simulation API
  slug: hashdit-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-simulation-api-openapi.yml
- filename: hashdit-token-security-api-openapi.yml
  format: yaml
  label: HashDit Token Security API
  slug: hashdit-token-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-token-security-api-openapi.yml
- filename: hashdit-transaction-security-api-openapi.yml
  format: yaml
  label: HashDit Transaction Security API
  slug: hashdit-transaction-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashdit/openapi/hashdit-transaction-security-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: hashdit.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - openai
hosts:
- cert_expires: Jun  6 21:38:47 2027 GMT
  host: www.hashdit.io
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 01:42:08 2027 GMT
  host: docs.hashdit.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: service.hashdit.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HashDit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HashDit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: HashDit
provider_slug: hashdit
slug: hashdit-domain-security
source_filename: hashdit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hashdit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  6 21:38:47 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.hashdit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 01:42:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: service.hashdit.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hashdit.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hashdit/security/hashdit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Crypto Security
- Scam Protection
- Token Scanner
- Web3 Tools
- Monitoring Platform
---
