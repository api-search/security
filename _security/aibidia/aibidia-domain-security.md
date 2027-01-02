---
api_specs:
- filename: aibidia-aibidia-tp-ai-api-api-openapi.yml
  format: yaml
  label: Aibidia Aibidia TP AI API
  slug: aibidia-aibidia-tp-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-aibidia-tp-ai-api-api-openapi.yml
- filename: aibidia-authorize-api-openapi.yml
  format: yaml
  label: Aibidia Authorize API
  slug: aibidia-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-authorize-api-openapi.yml
- filename: aibidia-create-session-api-openapi.yml
  format: yaml
  label: Aibidia Create Session API
  slug: aibidia-create-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-create-session-api-openapi.yml
- filename: aibidia-datainjections-api-openapi.yml
  format: yaml
  label: Aibidia Data Injections API
  slug: aibidia-datainjections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-datainjections-api-openapi.yml
- filename: aibidia-extracttypes-api-openapi.yml
  format: yaml
  label: Aibidia Extract Types API
  slug: aibidia-extracttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-extracttypes-api-openapi.yml
- filename: aibidia-health-api-openapi.yml
  format: yaml
  label: Aibidia Health API
  slug: aibidia-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aibidia/openapi/aibidia-health-api-openapi.yml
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
  domain: aibidia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - miro
  - notion
  - slack
hosts:
- cert_expires: Jan 25 22:48:27 2027 GMT
  host: www.aibidia.com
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
- cert_expires: Feb 20 08:27:09 2027 GMT
  host: otpm-api.aibidia.com
  hsts: null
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
- cert_expires: Feb 20 08:27:09 2027 GMT
  host: tpai-api.aibidia.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aibidia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aibidia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aibidia
provider_slug: aibidia
slug: aibidia-domain-security
source_filename: aibidia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aibidia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:48:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: otpm-api.aibidia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:27:09 2027 GMT\n  hsts: null\n- host: tpai-api.aibidia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:27:09 2027 GMT\n  hsts: null\ndomains:\n- domain: aibidia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - docusign\n  - google\n  - miro\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aibidia/security/aibidia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transfer Pricing
- Tax Technology
- Tax Compliance
- Regulatory Reporting
- Country-by-Country Reporting
- Financial Data
- Enterprise Software
- Data Ingestion
- Finland
---
