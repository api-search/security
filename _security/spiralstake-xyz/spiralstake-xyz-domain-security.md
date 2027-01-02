---
api_specs:
- filename: spiralstake-xyz-app-api-openapi.yml
  format: yaml
  label: Spiral Stake App API
  slug: spiralstake-xyz-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-app-api-openapi.yml
- filename: spiralstake-xyz-collateral-api-openapi.yml
  format: yaml
  label: Spiral Stake Collateral API
  slug: spiralstake-xyz-collateral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-collateral-api-openapi.yml
- filename: spiralstake-xyz-health-api-openapi.yml
  format: yaml
  label: Spiral Stake Health API
  slug: spiralstake-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-health-api-openapi.yml
- filename: spiralstake-xyz-markets-api-openapi.yml
  format: yaml
  label: Spiral Stake Markets API
  slug: spiralstake-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-markets-api-openapi.yml
- filename: spiralstake-xyz-ops-api-openapi.yml
  format: yaml
  label: Spiral Stake Ops API
  slug: spiralstake-xyz-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ops-api-openapi.yml
- filename: spiralstake-xyz-partner-api-openapi.yml
  format: yaml
  label: Spiral Stake Partner API
  slug: spiralstake-xyz-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-partner-api-openapi.yml
- filename: spiralstake-xyz-prices-api-openapi.yml
  format: yaml
  label: Spiral Stake Prices API
  slug: spiralstake-xyz-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-prices-api-openapi.yml
- filename: spiralstake-xyz-public-api-openapi.yml
  format: yaml
  label: Spiral Stake Public API
  slug: spiralstake-xyz-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-public-api-openapi.yml
- filename: spiralstake-xyz-ready-api-openapi.yml
  format: yaml
  label: Spiral Stake Ready API
  slug: spiralstake-xyz-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-ready-api-openapi.yml
- filename: spiralstake-xyz-stable-apy-api-openapi.yml
  format: yaml
  label: Spiral Stake Stable Apy API
  slug: spiralstake-xyz-stable-apy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-stable-apy-api-openapi.yml
- filename: spiralstake-xyz-strategies-api-openapi.yml
  format: yaml
  label: Spiral Stake Strategies API
  slug: spiralstake-xyz-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiralstake-xyz/openapi/spiralstake-xyz-strategies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spiralstake.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 14:58:34 2027 GMT
  host: spiralstake.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 13:13:07 2027 GMT
  host: docs.spiralstake.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 10:57:23 2027 GMT
  host: api.spiralstake.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spiral Stake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spiral Stake, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Spiral Stake
provider_slug: spiralstake-xyz
slug: spiralstake-xyz-domain-security
source_filename: spiralstake-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spiralstake.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:58:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.spiralstake.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.spiralstake.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 10:57:23 2027 GMT\n  hsts: false\ndomains:\n- domain: spiralstake.xyz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiralstake-xyz/security/spiralstake-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Blockchain
- DeFi
- Leverage
- Protocol
- Open Source
---
