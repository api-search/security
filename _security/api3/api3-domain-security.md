---
api_specs:
- filename: api3-airnodes-api-openapi.yml
  format: yaml
  label: API3 Airnodes API
  slug: api3-airnodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api3/openapi/api3-airnodes-api-openapi.yml
- filename: api3-signed-data-api-openapi.yml
  format: yaml
  label: API3 Signed Data API
  slug: api3-signed-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api3/openapi/api3-signed-data-api-openapi.yml
- filename: api3-status-api-openapi.yml
  format: yaml
  label: API3 Status API
  slug: api3-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api3/openapi/api3-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: api3.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 03:15:18 2027 GMT
  host: api3.org
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:32:38 2027 GMT
  host: market.api3.org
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
- cert_expires: Mar 16 08:34:55 2027 GMT
  host: docs.api3.org
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: API3 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API3, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: API3
provider_slug: api3
slug: api3-domain-security
source_filename: api3-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api3.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:15:18 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: market.api3.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:32:38 2027 GMT\n  hsts: null\n- host: docs.api3.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:34:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: api3.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api3/security/api3-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blockchain
- Oracle
- Decentralized
- Data Feed
- Price Feeds
- Web3
- DeFi
- Smart Contracts
- OEV
- dAPI
---
