---
api_specs:
- filename: chikocorp-com-batch-api-openapi.yml
  format: yaml
  label: ChikoCorp Batch API
  slug: chikocorp-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-batch-api-openapi.yml
- filename: chikocorp-com-batches-api-openapi.yml
  format: yaml
  label: ChikoCorp Batches API
  slug: chikocorp-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-batches-api-openapi.yml
- filename: chikocorp-com-cases-api-openapi.yml
  format: yaml
  label: ChikoCorp Cases API
  slug: chikocorp-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-cases-api-openapi.yml
- filename: chikocorp-com-credits-api-openapi.yml
  format: yaml
  label: ChikoCorp Credits API
  slug: chikocorp-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-credits-api-openapi.yml
- filename: chikocorp-com-preflight-api-openapi.yml
  format: yaml
  label: ChikoCorp Preflight API
  slug: chikocorp-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-preflight-api-openapi.yml
- filename: chikocorp-com-reports-api-openapi.yml
  format: yaml
  label: ChikoCorp Reports API
  slug: chikocorp-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-reports-api-openapi.yml
- filename: chikocorp-com-screen-api-openapi.yml
  format: yaml
  label: ChikoCorp Screen API
  slug: chikocorp-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-screen-api-openapi.yml
- filename: chikocorp-com-verification-api-openapi.yml
  format: yaml
  label: ChikoCorp Verification API
  slug: chikocorp-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-verification-api-openapi.yml
- filename: chikocorp-com-watchlist-api-openapi.yml
  format: yaml
  label: ChikoCorp Watchlist API
  slug: chikocorp-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-watchlist-api-openapi.yml
- filename: chikocorp-com-webhooks-api-openapi.yml
  format: yaml
  label: ChikoCorp Webhooks API
  slug: chikocorp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-webhooks-api-openapi.yml
- filename: chikocorp-com-x402-api-openapi.yml
  format: yaml
  label: ChikoCorp X402 API
  slug: chikocorp-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chikocorp-com/openapi/chikocorp-com-x402-api-openapi.yml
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
  domain: chikocorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 17:17:27 2027 GMT
  host: chikocorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 14:44:59 2027 GMT
  host: x402.chikocorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 06:41:43 2027 GMT
  host: usdt.chikocorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChikoCorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChikoCorp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChikoCorp
provider_slug: chikocorp-com
slug: chikocorp-com-domain-security
source_filename: chikocorp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chikocorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 17:17:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: x402.chikocorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:44:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: usdt.chikocorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:41:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chikocorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chikocorp-com/security/chikocorp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- x402
- Payments
- Stablecoins
- TRON
- Risk Screening
- Developer Tools
- Diagnostics
---
