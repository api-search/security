---
api_specs:
- filename: algotradertools-accounts-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Accounts API
  slug: algotradertools-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-accounts-api-openapi.yml
- filename: algotradertools-copiers-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Copiers API
  slug: algotradertools-copiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-copiers-api-openapi.yml
- filename: algotradertools-copy-events-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Copy events API
  slug: algotradertools-copy-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-copy-events-api-openapi.yml
- filename: algotradertools-followers-api-openapi.yml
  format: yaml
  label: Algo Trader Tools Followers API
  slug: algotradertools-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algotradertools/openapi/algotradertools-followers-api-openapi.yml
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
  domain: algotradertools.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 26 22:02:38 2027 GMT
  host: algotradertools.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 26 21:36:09 2027 GMT
  host: api.algotradertools.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Algo Trader Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Algo Trader Tools, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Algo Trader Tools
provider_slug: algotradertools
slug: algotradertools-domain-security
source_filename: algotradertools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: algotradertools.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:02:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.algotradertools.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:36:09 2027 GMT\n  hsts: null\ndomains:\n- domain: algotradertools.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/algotradertools/security/algotradertools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trading
- Cloud
- Meta Trader
- Copy Trading
- Finance
---
