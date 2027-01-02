---
api_specs:
- filename: stellaconnect-coaching-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Coaching API
  slug: stellaconnect-coaching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-coaching-api-openapi.yml
- filename: stellaconnect-data-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Data API
  slug: stellaconnect-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-data-api-openapi.yml
- filename: stellaconnect-employees-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Employees API
  slug: stellaconnect-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-employees-api-openapi.yml
- filename: stellaconnect-qa-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Qa API
  slug: stellaconnect-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-qa-api-openapi.yml
- filename: stellaconnect-recoveries-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Recoveries API
  slug: stellaconnect-recoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-recoveries-api-openapi.yml
- filename: stellaconnect-requests-api-openapi.yml
  format: yaml
  label: Stella Connect (Medallia Agent Connect) Requests API
  slug: stellaconnect-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellaconnect/openapi/stellaconnect-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stellaconnect.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: medallia.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - twilio
hosts:
- cert_expires: Feb 13 01:07:16 2027 GMT
  host: stellaconnect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: docs.medallia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.stellaconnect.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stella Connect (Medallia Agent Connect) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stella Connect (Medallia Agent Connect), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Stella Connect (Medallia Agent Connect)
provider_slug: stellaconnect
slug: stellaconnect-domain-security
source_filename: stellaconnect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stellaconnect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:07:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.medallia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stellaconnect.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stellaconnect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: medallia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stellaconnect/security/stellaconnect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Service
- Customer Feedback
- Quality Assurance
- Coaching
- Contact Center
- Surveys
- Customer Experience
- Software-as-a-Service
---
