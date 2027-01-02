---
api_specs:
- filename: messari-ai-api-openapi.yml
  format: yaml
  label: Messari AI API
  slug: messari-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-ai-api-openapi.yml
- filename: messari-assets-api-openapi.yml
  format: yaml
  label: Messari Assets API
  slug: messari-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-assets-api-openapi.yml
- filename: messari-datasets-api-openapi.yml
  format: yaml
  label: Messari Datasets API
  slug: messari-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-datasets-api-openapi.yml
- filename: messari-exchanges-api-openapi.yml
  format: yaml
  label: Messari Exchanges API
  slug: messari-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-exchanges-api-openapi.yml
- filename: messari-markets-api-openapi.yml
  format: yaml
  label: Messari Markets API
  slug: messari-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-markets-api-openapi.yml
- filename: messari-monitoring-api-openapi.yml
  format: yaml
  label: Messari Monitoring API
  slug: messari-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-monitoring-api-openapi.yml
- filename: messari-networks-api-openapi.yml
  format: yaml
  label: Messari Networks API
  slug: messari-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-networks-api-openapi.yml
- filename: messari-news-api-openapi.yml
  format: yaml
  label: Messari News API
  slug: messari-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-news-api-openapi.yml
- filename: messari-protocols-api-openapi.yml
  format: yaml
  label: Messari Protocols API
  slug: messari-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-protocols-api-openapi.yml
- filename: messari-research-api-openapi.yml
  format: yaml
  label: Messari Research API
  slug: messari-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-research-api-openapi.yml
- filename: messari-token-unlocks-api-openapi.yml
  format: yaml
  label: Messari Token Unlocks API
  slug: messari-token-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/messari/openapi/messari-token-unlocks-api-openapi.yml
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
  domain: messari.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Mar  5 06:16:24 2027 GMT
  host: messari.io
  hsts: null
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
- host: data.messari.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Messari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Messari, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Messari
provider_slug: messari
slug: messari-domain-security
source_filename: messari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: messari.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:16:24 2027 GMT\n  hsts: null\n- host: data.messari.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: messari.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/messari/security/messari-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web3
- Cryptocurrency
- Research
- Analytics
- Asset Data
- Fundamentals
- News
- Token Unlocks
---
