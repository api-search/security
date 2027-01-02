---
api_specs:
- filename: woox-account-api-openapi.yml
  format: yaml
  label: WOO X Account API
  slug: woox-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-account-api-openapi.yml
- filename: woox-asset-api-openapi.yml
  format: yaml
  label: WOO X Asset API
  slug: woox-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-asset-api-openapi.yml
- filename: woox-futures-api-openapi.yml
  format: yaml
  label: WOO X Futures API
  slug: woox-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-futures-api-openapi.yml
- filename: woox-isolatedmargin-api-openapi.yml
  format: yaml
  label: WOO X Isolated Margin API
  slug: woox-isolatedmargin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-isolatedmargin-api-openapi.yml
- filename: woox-public-api-openapi.yml
  format: yaml
  label: WOO X Public API
  slug: woox-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-public-api-openapi.yml
- filename: woox-spotmargin-api-openapi.yml
  format: yaml
  label: WOO X Spot Margin API
  slug: woox-spotmargin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-spotmargin-api-openapi.yml
- filename: woox-trade-api-openapi.yml
  format: yaml
  label: WOO X Trade API
  slug: woox-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woox/openapi/woox-trade-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: woox.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 07:54:42 2027 GMT
  host: woox.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 22:17:33 2027 GMT
  host: developer.woox.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 16:38:33 2027 GMT
  host: api.woox.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WOO X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WOO X, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: WOO X
provider_slug: woox
slug: woox-domain-security
source_filename: woox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: woox.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:54:42 2027 GMT\n  hsts: false\n- host: developer.woox.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:17:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.woox.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:38:33 2027 GMT\n  hsts: false\ndomains:\n- domain: woox.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/woox/security/woox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Derivatives
---
