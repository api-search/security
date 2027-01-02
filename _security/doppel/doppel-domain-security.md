---
api_specs:
- filename: doppel-alerts-api-openapi.yml
  format: yaml
  label: Doppel Alerts API
  slug: doppel-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-alerts-api-openapi.yml
- filename: doppel-brands-api-openapi.yml
  format: yaml
  label: Doppel Brands API
  slug: doppel-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-brands-api-openapi.yml
- filename: doppel-hrm-api-openapi.yml
  format: yaml
  label: Doppel Hrm API
  slug: doppel-hrm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-hrm-api-openapi.yml
- filename: doppel-phishing-simulation-api-openapi.yml
  format: yaml
  label: Doppel Phishing Simulation API
  slug: doppel-phishing-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-phishing-simulation-api-openapi.yml
- filename: doppel-protected-assets-api-openapi.yml
  format: yaml
  label: Doppel Protected Assets API
  slug: doppel-protected-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-protected-assets-api-openapi.yml
- filename: doppel-reports-api-openapi.yml
  format: yaml
  label: Doppel Reports API
  slug: doppel-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-reports-api-openapi.yml
- filename: doppel-scan-api-openapi.yml
  format: yaml
  label: Doppel Scan API
  slug: doppel-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-scan-api-openapi.yml
- filename: doppel-iocs-api-openapi.yml
  format: yaml
  label: Doppel Iocs API
  slug: doppel-iocs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-iocs-api-openapi.yml
- filename: doppel-reports-deprecated-api-openapi.yml
  format: yaml
  label: Doppel reports (deprecated) API
  slug: doppel-reports-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-reports-deprecated-api-openapi.yml
- filename: doppel-sms-responses-api-openapi.yml
  format: yaml
  label: Doppel Sms Responses API
  slug: doppel-sms-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-sms-responses-api-openapi.yml
- filename: doppel-urls-api-openapi.yml
  format: yaml
  label: Doppel URLS API
  slug: doppel-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doppel/openapi/doppel-urls-api-openapi.yml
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
  domain: doppel.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - globalsign
  - google
  - microsoft
  - notion
  - openai
  - salesforce
  - slack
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
- cert_expires: Feb 16 06:12:03 2027 GMT
  host: www.doppel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: doppel.readme.io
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
- cert_expires: Feb 16 06:12:03 2027 GMT
  host: api.doppel.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Doppel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doppel, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Doppel
provider_slug: doppel
slug: doppel-domain-security
source_filename: doppel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.doppel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:12:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: doppel.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.doppel.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 06:12:03 2027 GMT\n  hsts: null\ndomains:\n- domain: doppel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n \
  \ - anthropic\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - salesforce\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doppel/security/doppel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Cybersecurity
- Digital Risk Protection
- Social Engineering Defense
- Brand Protection
- Anti-Phishing
- Threat Intelligence
- Human Risk Management
- Takedowns
- Artificial Intelligence
- Social-Engineering
- Defense
---
