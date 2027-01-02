---
api_specs:
- filename: voxco-aicoder-api-openapi.yml
  format: yaml
  label: Voxco AICoder API
  slug: voxco-aicoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-aicoder-api-openapi.yml
- filename: voxco-codebooks-api-openapi.yml
  format: yaml
  label: Voxco Codebooks API
  slug: voxco-codebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-codebooks-api-openapi.yml
- filename: voxco-companies-api-openapi.yml
  format: yaml
  label: Voxco Companies API
  slug: voxco-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-companies-api-openapi.yml
- filename: voxco-exports-api-openapi.yml
  format: yaml
  label: Voxco Exports API
  slug: voxco-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-exports-api-openapi.yml
- filename: voxco-languages-api-openapi.yml
  format: yaml
  label: Voxco Languages API
  slug: voxco-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-languages-api-openapi.yml
- filename: voxco-questions-api-openapi.yml
  format: yaml
  label: Voxco Questions API
  slug: voxco-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-questions-api-openapi.yml
- filename: voxco-responses-api-openapi.yml
  format: yaml
  label: Voxco Responses API
  slug: voxco-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-responses-api-openapi.yml
- filename: voxco-sessions-api-openapi.yml
  format: yaml
  label: Voxco Sessions API
  slug: voxco-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-sessions-api-openapi.yml
- filename: voxco-studies-api-openapi.yml
  format: yaml
  label: Voxco Studies API
  slug: voxco-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-studies-api-openapi.yml
- filename: voxco-studyrespondents-api-openapi.yml
  format: yaml
  label: Voxco StudyRespondents API
  slug: voxco-studyrespondents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-studyrespondents-api-openapi.yml
- filename: voxco-users-api-openapi.yml
  format: yaml
  label: Voxco Users API
  slug: voxco-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voxco/openapi/voxco-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voxco.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - google
  - microsoft
  - postman
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goascribe.us
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 02:57:06 2027 GMT
  host: www.voxco.com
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
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: na1.voxco.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 28 18:54:31 2027 GMT
  host: api.goascribe.us
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Voxco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voxco, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Voxco
provider_slug: voxco
slug: voxco-domain-security
source_filename: voxco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.voxco.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 02:57:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na1.voxco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.goascribe.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 18:54:31 2027 GMT\n  hsts: false\ndomains:\n- domain: voxco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: goascribe.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voxco/security/voxco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Survey Software
- Market Research
- CATI
- Omnichannel
- Text Analytics
- Data Collection
- Panel Management
---
