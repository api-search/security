---
api_specs:
- filename: wealth-x-dossiers-api-openapi.yml
  format: yaml
  label: Wealth-X Dossiers API
  slug: wealth-x-dossiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-dossiers-api-openapi.yml
- filename: wealth-x-reference-api-openapi.yml
  format: yaml
  label: Wealth-X Reference API
  slug: wealth-x-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-reference-api-openapi.yml
- filename: wealth-x-search-api-openapi.yml
  format: yaml
  label: Wealth-X Search API
  slug: wealth-x-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-search-api-openapi.yml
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
  domain: wealthx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 16:01:50 2027 GMT
  host: www.wealthx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 16:50:51 2027 GMT
  host: wealthx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: developers.wealthx.com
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
name: Wealth-X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wealth-X, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wealth-X
provider_slug: wealth-x
slug: wealth-x-domain-security
source_filename: wealth-x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wealthx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:01:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wealthx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 16:50:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.wealthx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wealthx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wealth-x/security/wealth-x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Wealth Intelligence
- Data
- UHNW
- Prospecting
- Financial Services
- CRM
- People Data
- Altrata
- GraphQL
- MCP
- Wealth Screening
---
