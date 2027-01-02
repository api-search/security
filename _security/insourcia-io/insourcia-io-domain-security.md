---
api_specs:
- filename: insourcia-io-auth-api-openapi.yml
  format: yaml
  label: Insourcia Auth API
  slug: insourcia-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-auth-api-openapi.yml
- filename: insourcia-io-company-api-openapi.yml
  format: yaml
  label: Insourcia Company API
  slug: insourcia-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-company-api-openapi.yml
- filename: insourcia-io-directors-api-openapi.yml
  format: yaml
  label: Insourcia Directors API
  slug: insourcia-io-directors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-directors-api-openapi.yml
- filename: insourcia-io-documents-api-openapi.yml
  format: yaml
  label: Insourcia Documents API
  slug: insourcia-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-documents-api-openapi.yml
- filename: insourcia-io-events-api-openapi.yml
  format: yaml
  label: Insourcia Events API
  slug: insourcia-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-events-api-openapi.yml
- filename: insourcia-io-financials-api-openapi.yml
  format: yaml
  label: Insourcia Financials API
  slug: insourcia-io-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-financials-api-openapi.yml
- filename: insourcia-io-search-api-openapi.yml
  format: yaml
  label: Insourcia Search API
  slug: insourcia-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-search-api-openapi.yml
- filename: insourcia-io-veille-api-openapi.yml
  format: yaml
  label: Insourcia Veille API
  slug: insourcia-io-veille-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-veille-api-openapi.yml
- filename: insourcia-io-webhooks-api-openapi.yml
  format: yaml
  label: Insourcia Webhooks API
  slug: insourcia-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insourcia-io/openapi/insourcia-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: insourcia.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 12 23:33:52 2027 GMT
  host: insourcia.io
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
- cert_expires: Feb 12 21:32:47 2027 GMT
  host: api.insourcia.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Insourcia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insourcia, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Insourcia
provider_slug: insourcia-io
slug: insourcia-io-domain-security
source_filename: insourcia-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: insourcia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:33:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.insourcia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:32:47 2027 GMT\n  hsts: null\ndomains:\n- domain: insourcia.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insourcia-io/security/insourcia-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Private Market Intelligence
- AI Integration
- Financial Data
- Company Search
- Risk Assessment
---
