---
api_specs:
- filename: nirvana-cost-estimation-api-openapi.yml
  format: yaml
  label: Nirvana Health Cost Estimation API
  slug: nirvana-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvana/openapi/nirvana-cost-estimation-api-openapi.yml
- filename: nirvana-coverage-scan-api-openapi.yml
  format: yaml
  label: Nirvana Health Coverage Scan API
  slug: nirvana-coverage-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvana/openapi/nirvana-coverage-scan-api-openapi.yml
- filename: nirvana-eligibility-api-openapi.yml
  format: yaml
  label: Nirvana Health Eligibility API
  slug: nirvana-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvana/openapi/nirvana-eligibility-api-openapi.yml
- filename: nirvana-medicaid-api-openapi.yml
  format: yaml
  label: Nirvana Health Medicaid API
  slug: nirvana-medicaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvana/openapi/nirvana-medicaid-api-openapi.yml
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
  domain: meetnirvana.com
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  6 21:18:53 2027 GMT
  host: www.meetnirvana.com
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
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: nirvana-docs.readme.io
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
- cert_expires: Mar  5 17:38:13 2027 GMT
  host: coverage-api.meetnirvana.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nirvana Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nirvana Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nirvana Health
provider_slug: nirvana
slug: nirvana-domain-security
source_filename: nirvana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.meetnirvana.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:18:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: nirvana-docs.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: coverage-api.meetnirvana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 17:38:13 2027 GMT\n  hsts: null\ndomains:\n- domain: meetnirvana.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  -\
  \ atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nirvana/security/nirvana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Insurance
- Eligibility
- Benefits
- Cost Estimation
- Behavioral Health
---
