---
api_specs:
- filename: pigment-blocksapi-api-openapi.yml
  format: yaml
  label: Pigment BlocksApi API
  slug: pigment-blocksapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-blocksapi-api-openapi.yml
- filename: pigment-export-api-openapi.yml
  format: yaml
  label: Pigment Export API
  slug: pigment-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-export-api-openapi.yml
- filename: pigment-exportv1-api-openapi.yml
  format: yaml
  label: Pigment ExportV1 API
  slug: pigment-exportv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-exportv1-api-openapi.yml
- filename: pigment-importconfigurationapi-api-openapi.yml
  format: yaml
  label: Pigment ImportConfigurationApi API
  slug: pigment-importconfigurationapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-importconfigurationapi-api-openapi.yml
- filename: pigment-importv1-api-openapi.yml
  format: yaml
  label: Pigment ImportV1 API
  slug: pigment-importv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-importv1-api-openapi.yml
- filename: pigment-viewapi-api-openapi.yml
  format: yaml
  label: Pigment ViewApi API
  slug: pigment-viewapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-viewapi-api-openapi.yml
- filename: pigment-application-api-api-openapi.yml
  format: yaml
  label: Pigment Application API
  slug: pigment-application-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-application-api-api-openapi.yml
- filename: pigment-import-api-api-openapi.yml
  format: yaml
  label: Pigment Import API
  slug: pigment-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-import-api-api-openapi.yml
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
  domain: pigment.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pigment.app
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 08:29:36 2027 GMT
  host: www.pigment.com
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
- cert_expires: Mar  8 14:11:21 2027 GMT
  host: kb.pigment.com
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
- cert_expires: Jan 27 08:04:31 2027 GMT
  host: pigment.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pigment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pigment, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pigment
provider_slug: pigment
slug: pigment-domain-security
source_filename: pigment-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pigment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:29:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: kb.pigment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:11:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pigment.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:04:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pigment.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n\
  \  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pigment.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pigment/security/pigment-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Software
- Business Planning
- Financial Planning
- FP&A
- Analytics
- EPM
- Data Integration
- MCP
- SCIM
- Data Platform
- Visualization
- Collaboration
---
