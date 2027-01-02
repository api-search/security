---
api_specs:
- filename: vesper-pools-api-openapi.yml
  format: yaml
  label: Vesper Finance Pools API
  slug: vesper-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesper/openapi/vesper-pools-api-openapi.yml
- filename: vesper-rates-api-openapi.yml
  format: yaml
  label: Vesper Finance Rates API
  slug: vesper-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesper/openapi/vesper-rates-api-openapi.yml
- filename: vesper-tvl-api-openapi.yml
  format: yaml
  label: Vesper Finance TVL API
  slug: vesper-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesper/openapi/vesper-tvl-api-openapi.yml
- filename: vesper-vsp-api-openapi.yml
  format: yaml
  label: Vesper Finance VSP API
  slug: vesper-vsp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vesper/openapi/vesper-vsp-api-openapi.yml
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
  domain: vesper.finance
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Feb 10 23:51:38 2027 GMT
  host: vesper.finance
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 19:00:53 2027 GMT
  host: docs.vesper.finance
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  2 16:47:02 2027 GMT
  host: api.vesper.finance
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vesper Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vesper Finance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vesper Finance
provider_slug: vesper
slug: vesper-domain-security
source_filename: vesper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vesper.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:51:38 2027 GMT\n  hsts: false\n- host: docs.vesper.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:00:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vesper.finance\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:47:02 2027 GMT\n  hsts: null\ndomains:\n- domain: vesper.finance\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/vesper/security/vesper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Yield Aggregator
- Liquidity Pools
- APY
- Staking
- VSP Token
- Ethereum
- Polygon
- Avalanche
- Optimism
---
