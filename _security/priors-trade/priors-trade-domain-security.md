---
api_specs:
- filename: priors-trade-credit-api-openapi.yml
  format: yaml
  label: Priors Credit API
  slug: priors-trade-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-credit-api-openapi.yml
- filename: priors-trade-media-api-openapi.yml
  format: yaml
  label: Priors Media API
  slug: priors-trade-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-media-api-openapi.yml
- filename: priors-trade-pool-api-openapi.yml
  format: yaml
  label: Priors Pool API
  slug: priors-trade-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-pool-api-openapi.yml
- filename: priors-trade-stocks-api-openapi.yml
  format: yaml
  label: Priors Stocks API
  slug: priors-trade-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/priors-trade/openapi/priors-trade-stocks-api-openapi.yml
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
  domain: priors.trade
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 21:52:12 2027 GMT
  host: priors.trade
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 21 07:46:15 2027 GMT
  host: api.priors.trade
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Priors Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Priors, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Priors
provider_slug: priors-trade
slug: priors-trade-domain-security
source_filename: priors-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: priors.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:52:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.priors.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 07:46:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: priors.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/priors-trade/security/priors-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Cryptocurrency
- Artificial Intelligence
- Lending
- DeFi
---
