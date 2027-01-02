---
api_specs:
- filename: 1forge-forex-stream-asyncapi.yml
  format: yaml
  label: 1Forge Forex Stream
  slug: 1forge-forex-stream
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/1forge/asyncapi/1forge-forex-stream-asyncapi.yml
- filename: 1forge-convert-api-openapi.yml
  format: yaml
  label: 1Forge Convert API
  slug: 1forge-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1forge/openapi/1forge-convert-api-openapi.yml
- filename: 1forge-market-status-api-openapi.yml
  format: yaml
  label: 1Forge Market Status API
  slug: 1forge-market-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1forge/openapi/1forge-market-status-api-openapi.yml
- filename: 1forge-quota-api-openapi.yml
  format: yaml
  label: 1Forge Quota API
  slug: 1forge-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1forge/openapi/1forge-quota-api-openapi.yml
- filename: 1forge-quotes-api-openapi.yml
  format: yaml
  label: 1Forge Quotes API
  slug: 1forge-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1forge/openapi/1forge-quotes-api-openapi.yml
- filename: 1forge-symbols-api-openapi.yml
  format: yaml
  label: 1Forge Symbols API
  slug: 1forge-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1forge/openapi/1forge-symbols-api-openapi.yml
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
  domain: 1forge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Jan 21 23:09:47 2027 GMT
  host: 1forge.com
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
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: sockets.1forge.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: api.1forge.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 1Forge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1Forge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: 1Forge
provider_slug: 1forge
slug: 1forge-domain-security
source_filename: 1forge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1forge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:09:47 2027 GMT\n  hsts: false\n- host: sockets.1forge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: false\n- host: api.1forge.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: 1forge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/1forge/security/1forge-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Foreign Exchange
- Cryptocurrency
- Market Data
- Financial Data
- Real-Time Data
- Real-Time
---
