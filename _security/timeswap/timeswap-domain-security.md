---
api_specs:
- filename: timeswap-fastapi-api-openapi.yml
  format: yaml
  label: Timeswap FastAPI API
  slug: timeswap-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeswap/openapi/timeswap-fastapi-api-openapi.yml
- filename: timeswap-paulygon-api-openapi.yml
  format: yaml
  label: Timeswap Paulygon API
  slug: timeswap-paulygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeswap/openapi/timeswap-paulygon-api-openapi.yml
- filename: timeswap-pools-api-openapi.yml
  format: yaml
  label: Timeswap Pools API
  slug: timeswap-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeswap/openapi/timeswap-pools-api-openapi.yml
- filename: timeswap-taskon-api-openapi.yml
  format: yaml
  label: Timeswap TaskON API
  slug: timeswap-taskon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeswap/openapi/timeswap-taskon-api-openapi.yml
- filename: timeswap-token-api-openapi.yml
  format: yaml
  label: Timeswap Token API
  slug: timeswap-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timeswap/openapi/timeswap-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: timeswap.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 02:37:00 2027 GMT
  host: timeswap.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 02:37:00 2027 GMT
  host: api.timeswap.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Timeswap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Timeswap, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Timeswap
provider_slug: timeswap
slug: timeswap-domain-security
source_filename: timeswap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timeswap.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:37:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.timeswap.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:37:00 2027 GMT\n  hsts: null\ndomains:\n- domain: timeswap.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timeswap/security/timeswap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Web3
- DeFi
- Lending
- Borrowing
- Liquidity Pools
- Fixed Income
- Blockchain
- Cryptocurrency
---
