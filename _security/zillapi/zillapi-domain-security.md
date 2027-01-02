---
api_specs:
- filename: zillapi-account-api-openapi.yml
  format: yaml
  label: ZillAPI Account API
  slug: zillapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-account-api-openapi.yml
- filename: zillapi-buildings-api-openapi.yml
  format: yaml
  label: ZillAPI Buildings API
  slug: zillapi-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-buildings-api-openapi.yml
- filename: zillapi-jobs-api-openapi.yml
  format: yaml
  label: ZillAPI Jobs API
  slug: zillapi-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-jobs-api-openapi.yml
- filename: zillapi-listings-api-openapi.yml
  format: yaml
  label: ZillAPI Listings API
  slug: zillapi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-listings-api-openapi.yml
- filename: zillapi-properties-api-openapi.yml
  format: yaml
  label: ZillAPI Properties API
  slug: zillapi-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-properties-api-openapi.yml
- filename: zillapi-search-api-openapi.yml
  format: yaml
  label: ZillAPI Search API
  slug: zillapi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-search-api-openapi.yml
- filename: zillapi-webhooks-api-openapi.yml
  format: yaml
  label: ZillAPI Webhooks API
  slug: zillapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zillapi/openapi/zillapi-webhooks-api-openapi.yml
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
  domain: zillapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 19:52:48 2027 GMT
  host: www.zillapi.com
  hsts: false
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
- cert_expires: Jan 24 19:55:55 2027 GMT
  host: zillapi.com
  hsts: false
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
- cert_expires: Jan 24 19:55:55 2027 GMT
  host: api.zillapi.com
  hsts: false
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
name: ZillAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZillAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ZillAPI
provider_slug: zillapi
slug: zillapi-domain-security
source_filename: zillapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zillapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:52:48 2027 GMT\n  hsts: false\n- host: zillapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:55:55 2027 GMT\n  hsts: false\n- host: api.zillapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:55:55 2027 GMT\n  hsts: false\ndomains:\n- domain: zillapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zillapi/security/zillapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- PropTech
- Property Data
- Zillow
- Zestimate
- Valuation
- AVM
- Listings
- MCP
- AI Agents
- REST API
---
