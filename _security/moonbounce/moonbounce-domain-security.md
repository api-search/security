---
api_specs:
- filename: moonbounce-batch-processing-api-openapi.yml
  format: yaml
  label: Moonbounce Batch Processing API
  slug: moonbounce-batch-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-batch-processing-api-openapi.yml
- filename: moonbounce-create-jobs-api-openapi.yml
  format: yaml
  label: Moonbounce Create Jobs API
  slug: moonbounce-create-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-create-jobs-api-openapi.yml
- filename: moonbounce-get-jobs-api-openapi.yml
  format: yaml
  label: Moonbounce Get Jobs API
  slug: moonbounce-get-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-get-jobs-api-openapi.yml
- filename: moonbounce-labels-api-openapi.yml
  format: yaml
  label: Moonbounce Labels API
  slug: moonbounce-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moonbounce/openapi/moonbounce-labels-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moonbounce.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clavata.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 21 01:18:22 2027 GMT
  host: moonbounce.io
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
- cert_expires: Mar 13 07:39:44 2027 GMT
  host: docs.clavata.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: gateway.app.clavata.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Moonbounce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moonbounce, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Moonbounce
provider_slug: moonbounce
slug: moonbounce-domain-security
source_filename: moonbounce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moonbounce.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:18:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.clavata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 07:39:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: gateway.app.clavata.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: moonbounce.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: clavata.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moonbounce/security/moonbounce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Content Moderation
- Trust and Safety
- AI Governance
- Policy Enforcement
- Content Evaluation
---
